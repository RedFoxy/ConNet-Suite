# Consenso Cookie - Documentazione Tecnica

*[Read in English](README-COOKIES_EN.md)*

## Indice

1. [Cos'è e perché](#cosè-e-perché)
2. [Categorie e schema di consenso](#categorie-e-schema-di-consenso)
3. [UI: banner e pannello preferenze](#ui-banner-e-pannello-preferenze)
4. [Come i singoli strumenti leggono il consenso](#come-i-singoli-strumenti-leggono-il-consenso)
5. [Pagina pubblica /cookie-policy](#pagina-pubblica-cookie-policy)
6. [Come aggiungere un nuovo strumento o categoria](#come-aggiungere-un-nuovo-strumento-o-categoria)
7. [File coinvolti](#file-coinvolti)
8. [Errori da evitare](#errori-da-evitare)

---

## Cos'è e perché

Il portale usa cookie tecnici (sempre attivi) più alcuni strumenti facoltativi di terze parti (mappa, analytics): per obbligo GDPR/ePrivacy questi ultimi non possono partire senza un consenso esplicito dell'utente. Il consenso è **granulare per categoria**: si può autorizzare "Esperienza" senza toccare "Misurazione" e viceversa.

Il meccanismo è client-side: decide se iniettare lo `<script>` di uno strumento guardando una preferenza salvata in `localStorage`. Non cancella cookie e non blocca nulla a livello di rete. Ogni strumento deve leggere quella preferenza e rispettarla: uno nuovo aggiunto senza il controllo corrispondente (vedi [sezione 6](#come-aggiungere-un-nuovo-strumento-o-categoria)) parte senza consenso e viola il principio "opt-in prima del tracciamento".

---

## Categorie e schema di consenso

Le categorie ricalcano un modello diffuso nel settore (necessari/funzionalità/esperienza/misurazione/marketing), con testi scritti su misura per il progetto:

| Categoria | Sempre mostrata? | Cosa copre oggi | Toggle disattivabile |
|---|---|---|---|
| **Necessari** | Sì | Sessione, CSRF, 2FA "ricorda dispositivo", cookie antifrode di Stripe, Cloudflare Turnstile sui moduli pubblici (anti-spam, nessun cookie di profilazione, dalla v1.127.1), Google reCAPTCHA v2 se attivo (`_GRECAPTCHA`, cookie tecnico di sicurezza di Google LLC, riga mostrata solo con reCAPTCHA attivo, dalla v1.127.2) | No - sempre attiva, switch disabilitato in UI |
| **Funzionalità** | Solo se in uso | Nessuno strumento attualmente la usa | - |
| **Esperienza** | Sì | Mappa Google Maps nella pagina di dettaglio evento e nelle pagine location; video YouTube/Vimeo incorporati nei contenuti editoriali (es. blocchi homepage) | Sì |
| **Misurazione** | Solo se `GA4_MEASUREMENT_ID` o `CLARITY_PROJECT_ID` sono configurati | Google Analytics 4, Microsoft Clarity | Sì |
| **Marketing** | Solo se in uso | Nessuno strumento attualmente la usa | - |

Una categoria compare nel pannello preferenze e nella cookie policy **solo se ha almeno uno strumento realmente configurato**, per scelta: non si mostra un interruttore che non controlla nulla.

**Storage**: `localStorage`, chiave `connet_cookie_consent_v3`, valore JSON:

```json
{ "necessary": true, "functionality": false, "experience": false, "measurement": false, "marketing": false }
```

`necessary` è sempre `true` e non richiede scelta. Le versioni precedenti della chiave (`connet_cookie_consent_v2` e più vecchie, un flag binario `"all"`/`"essential"`) sono ignorate: la chiave cambia versione di proposito ogni volta che il meccanismo di consenso cambia in modo sostanziale, così tutti gli utenti rivedono la scelta con la nuova UI. Il vecchio valore non va convertito in silenzio.

### Helper condiviso `window.WOConsent`

Definito in cima all'`<head>` di `base.html`, prima di qualunque script condizionato al consenso:

```js
window.WOConsent.get()               // oggetto corrente o null se l'utente non ha ancora scelto
window.WOConsent.has('measurement')  // true/false per una singola categoria
window.WOConsent.save({...})         // scrive l'intero oggetto (necessary forzato a true)
window.WOConsent.grant(['experience']) // autorizza SOLO le categorie indicate, senza toccare le altre
```

`grant()` è pensato per i casi in cui l'utente accetta una singola categoria da un punto puntuale della UI (es. il bottone "Carica mappa" sotto una mappa non ancora caricata) e **non** deve mai impostare anche le altre categorie. Nella prima versione del meccanismo c'era proprio questo bug: il bottone "carica solo la mappa" salvava "tutto accettato" e quindi accettava anche gli analytics.

---

## UI: banner e pannello preferenze

Il markup di entrambi è in `app/templates/base.html`, il JS in `app/static/js/base/cookie-banner.js`:

- **Banner** (`#gdpr-cookie-banner`): barra fissa in basso, mostrata se `WOConsent.get()` è `null` (nessuna scelta salvata). Tre pulsanti: **Personalizza** (apre il pannello), **Rifiuta tutto**, **Accetta tutto**.
- **Pannello preferenze** (`#cookieDetailsModal`, Bootstrap modal): una card per categoria attiva, con switch (`form-check form-switch`) e descrizione. In fondo: **Rifiuta tutto** / **Accetta tutto** / **Salva le preferenze** (quest'ultimo legge lo stato corrente degli switch). Link alla [cookie policy completa](#pagina-pubblica-cookie-policy).
- **Riapertura**: il link "Gestisci cookie" nel footer non cancella la scelta salvata: riapre il pannello (`bootstrap.Modal.getOrCreateInstance(...).show()`, **mai** `new bootstrap.Modal()`) precompilato con i valori correnti, tramite l'evento `show.bs.modal` che richiama `syncSwitchesFromStorage()`.
- Tutti i pulsanti che salvano una scelta fanno subito `location.reload()`: gli script condizionati in `<head>` ripartono (o restano fermi) con lo stato aggiornato, senza gestire lato client l'iniezione e la rimozione di ogni strumento.

---

## Come i singoli strumenti leggono il consenso

| Strumento | File | Categoria | Come è gated |
|---|---|---|---|
| Google Analytics 4 | `app/templates/base.html` (head) | `measurement` | `if (!window.WOConsent.has('measurement')) return;` prima di iniettare `gtag.js` |
| Microsoft Clarity | `app/templates/base.html` (head) | `measurement` | Stesso gate di GA4, prima del tag ufficiale Clarity |
| Google Maps (mappa evento e location) | `app/templates/partials/_map_consent_script.html` (incluso da `events/_event_header.html` e `locations/location_page.html`) | `experience` | Al load pagina: `if (window.WOConsent.has('experience')) loadAllMaps();`. Il bottone "Carica mappa" per-singola-mappa chiama `WOConsent.grant(['experience'])`, mai un consenso più ampio |
| Video YouTube/Vimeo (contenuti CMS, es. blocchi homepage) | `app/static/js/base/embed-consent.js` (caricato da `base.html` a fine `<body>`) | `experience` | L'iframe è salvato in DB **senza** `src` diretto (vedi sotto): a `DOMContentLoaded`, ogni `iframe[data-consent-src]` viene idratato subito se `WOConsent.has('experience')`, altrimenti sostituito da un placeholder con bottone "Carica contenuto" che chiama `WOConsent.grant(['experience'])` solo al click |

GA4 e Clarity dipendono **anche** da una `AppSetting` (`GA4_MEASUREMENT_ID`, `CLARITY_PROJECT_ID`, in Admin → Impostazioni → tab Analytics): se l'ID non è configurato lo script non compare nemmeno nel markup, qualunque sia il consenso. I due controlli sono indipendenti e servono entrambi.

**Domini ammessi dalla CSP** (`app/__init__.py:_CSP_POLICY`): GA4/GTM `www.googletagmanager.com`, `*.googletagmanager.com`, `*.google-analytics.com`, `*.analytics.google.com`, `*.g.doubleclick.net`, `www.google.com`; Tag Assistant `tagassistant.google.com` (script, connect, frame); Clarity `www.clarity.ms`, `*.clarity.ms` (script reale su `scripts.clarity.ms`, raccolta su `*.clarity.ms`), pixel `c.clarity.ms`/`c.bing.com`. Un dominio mancante blocca lo strumento solo lato browser (errore "Refused to load… Content Security Policy" in console), senza errori server.

### Video YouTube/Vimeo nei contenuti CMS

I blocchi editoriali liberi (TinyMCE) possono contenere un `<iframe>` video. A differenza di GA4, Clarity e mappa, qui il contenuto è HTML libero scritto dallo staff e non uno script fisso nel codice, quindi il gate si applica già al **salvataggio**, oltre che alla lettura. Oggi lo prevedono: le colonne homepage (`HomeContentColumnTranslation.body`), la descrizione evento (`EventTranslation.description`), la descrizione di biglietto/gadget/opzione evento (`EventTicketTranslation`/`GadgetTranslation`/`EventOptionTranslation.description`), le FAQ di Dealer's Den/Panel/Volontari (`PageFAQ.answer`/`PageFAQTranslation.answer`) e la descrizione dipartimento volontari (`VolunteerDepartmentTranslation.description`). Tutti usano lo stesso `extended_valid_elements` (preset `page_embed`, `compact`, `kit` e `department` di `static/js/wo-tinymce.js`, v1.136.0) e lo stesso sanitizer al salvataggio (le FAQ e la descrizione dipartimento condividono un solo punto di codice: `sanitize_faq_answer()`, alias di `sanitize_content_with_embeds()`). Per abilitarlo su un ulteriore campo, applica lo stesso pattern (vedi sezione 6 più sotto).

**Nota**: `PageWelcomeTranslation.content` (banner di benvenuto Dealer's Den/Panel/Volontari) e `CustomPageTranslation.content` (pagine CMS libere) restano su `sanitize_welcome()` semplice: niente video, solo l'allowlist di base. Prima del 14/09/2026 questi due campi non avevano nessuna sanitizzazione.

- **Salvataggio** (tutti i campi elencati sopra chiamano `sanitize_content_with_embeds()`, o il suo alias `sanitize_faq_answer()`, in `app/utils/content.py`): il body passa da bleach con l'allowlist di `sanitize_welcome` più `<iframe>`. Un `<iframe src="...">` viene poi accettato solo se l'host è tra quelli già allowlistati in `frame-src` della CSP (`app/__init__.py:_CSP_POLICY`: YouTube, YouTube-nocookie, Vimeo); altrimenti l'intero iframe viene scartato. Per un iframe accettato, l'URL YouTube viene riscritto sul dominio `-nocookie` (meno tracciamento anche a consenso dato) e **spostato** dall'attributo `src` a `data-consent-src`/`data-consent-category="experience"` (più, quando disponibili, `data-consent-thumb`/`data-consent-open-url` per l'anteprima cliccabile): in DB non finisce mai un `src` diretto verso un dominio di terze parti.
- **Lettura**: `index.html` (e qualunque altro template) continua a fare `{{ t.body|safe }}` senza modifiche: l'HTML salvato non ha `src`, quindi il browser non scarica nulla finché lo script generico `static/js/base/embed-consent.js` (caricato da `base.html`) non idrata l'iframe (vedi tabella sopra).
- Un iframe salvato **prima** di questa protezione (con `src` diretto già in DB) resta pericoloso finché non viene ripassato a mano da `sanitize_content_with_embeds()`: non c'è una migrazione automatica dei contenuti esistenti.

---

## Pagina pubblica /cookie-policy

Route `shop.cookie_policy` (`app/blueprints/shop/pages.py`), template `app/templates/cookie_policy.html`. Contenuto:

- Titolare del trattamento (letto dagli `AppSetting` `ISSUER_*`, stessi usati nel footer e nelle ricevute).
- Una sezione per categoria attiva, con tabella per singolo strumento: nome tecnico, fornitore, durata, finalità.
- Le sezioni "Misurazione" (e le singole righe GA4/Clarity al suo interno) compaiono solo se il relativo `AppSetting` è configurato, come nel pannello preferenze: non si documenta uno strumento che non gira.
- Un bottone in cima che riapre `#cookieDetailsModal` (stesso markup/JS di `base.html`, dato che la pagina estende `base.html`).

Linkata da: pannello preferenze (`base.html`), footer (`base.html`), sitemap (`shop.sitemap_pages_xml`) e `llms.txt` (`shop.llms_txt`).

> GA4 e Microsoft Clarity, gli unici due strumenti oggi nella categoria "Misurazione", sono documentati anche in [`README-SEO.md`](README-SEO.md#analytics-google-analytics-4--microsoft-clarity) per la parte degli `AppSetting` che li abilitano. Il meccanismo di consenso è descritto solo qui.

---

## Come aggiungere un nuovo strumento o categoria

1. **Se lo strumento appartiene a una categoria già esistente** (es. un nuovo tool di misurazione oltre GA4/Clarity):
   - Aggiungi l'`AppSetting` che lo abilita/disabilita (segui il pattern `CLARITY_PROJECT_ID` in `init-setup.py`).
   - Nel blocco `<script>` condizionato in `base.html`, apri con `if (!window.WOConsent.has('<categoria>')) return;` prima di iniettare qualunque cosa tocchi rete/cookie di terze parti.
   - Aggiungi la riga corrispondente nella tabella della categoria in `cookie_policy.html`, dentro il blocco `{% if ... %}` che già condiziona quella categoria.
2. **Se serve una categoria nuova** (es. "Marketing" con il primo strumento reale):
   - Aggiungi la card nel pannello preferenze (`base.html`, dentro `#cookieDetailsModal`) con un `{% if has_<categoria>_trackers %}` calcolato dagli `AppSetting` pertinenti, sul modello di `has_measurement_trackers`.
   - Aggiungi `'<categoria>'` all'array `ALL_CATEGORIES` in `static/js/base/cookie-banner.js` (serve a `syncSwitchesFromStorage`/`saveFromSwitches`/`acceptAll`/`rejectAll` per includerla).
   - Aggiungi la sezione corrispondente in `cookie_policy.html`.
   - `window.WOConsent.DEFAULTS` in `base.html` (head) deve includere la nuova chiave con default `false`.
3. **Mai** far partire uno script di terze parti solo perché un `AppSetting` è valorizzato: il gate sul consenso è sempre il primo controllo nel blocco, prima di qualunque altra condizione.
4. **Se serve abilitare i video embed (YouTube/Vimeo) su un nuovo campo HTML editoriale** (oltre a quelli già elencati sopra):
   - Configura l'editor di quel campo con un preset di `static/js/wo-tinymce.js` che ha già `extended_valid_elements: 'iframe[src|width|height|name|align|frameborder|allow|allowfullscreen|referrerpolicy|title|loading|style]'` e `media_live_embeds: true` (`page_embed`, `compact`, `kit`, `department`), oppure passa le due chiavi come override a `WOTinymce.init` (esempi: `app/templates/admin/home_content/row_edit.html`, `app/templates/admin/event_detail/description.html`).
   - Nel salvataggio lato server, sostituisci `sanitize_welcome(...)` con `sanitize_content_with_embeds(...)` (import da `app.utils.content`) per quel campo specifico. **Non** cambiare `sanitize_welcome`: l'iframe verrebbe ammesso ovunque, anche nei campi senza il gate JS lato client.
   - Non serve toccare `base.html` né `embed-consent.js`: lo script di idratazione (`iframe[data-consent-src]`) è generico e gira su qualunque pagina, non solo su home/eventi.
   - Il rendering del campo deve già passare da `|safe` in Jinja (necessario per qualunque HTML libero, non specifico ai video).

---

## File coinvolti

| File | Ruolo |
|---|---|
| `app/templates/base.html` | Helper `WOConsent`, banner, pannello preferenze, script GA4/Clarity (inline) |
| `app/static/js/base/cookie-banner.js`, `embed-consent.js` | JS di gestione consenso (banner/preferenze) e gate degli embed video |
| `app/templates/partials/_map_consent_script.html` | Iniezione mappa Google Maps condizionata alla categoria `experience` (testata evento, pagina location) |
| `app/templates/cookie_policy.html` | Pagina pubblica di dettaglio per categoria/strumento |
| `app/blueprints/shop/pages.py`, `app/blueprints/shop/seo.py` | Route `/cookie-policy`, voce in `sitemap.xml` e in `llms.txt` |
| `app/blueprints/admin/settings.py`, `init-setup.py` | `AppSetting` che abilitano i singoli strumenti (`GA4_MEASUREMENT_ID`, `CLARITY_PROJECT_ID`) - tab Analytics |
| `app/utils/content.py` (`sanitize_content_with_embeds`) | Sanitizzazione + gate a monte (salvataggio) degli `<iframe>` video nei contenuti CMS |
| `app/blueprints/admin/home_content.py` | Usa `sanitize_content_with_embeds` per il body delle colonne homepage |
| `app/blueprints/admin/events.py` | Usa `sanitize_content_with_embeds` per descrizione evento, biglietto, gadget e opzione |
| `app/blueprints/admin/dealers.py`, `panels.py`, `volunteers.py` | Usano `sanitize_faq_answer` (= `sanitize_content_with_embeds`) per le FAQ; `volunteers.py` anche per la descrizione dipartimento |

---

## Errori da evitare

- **Non** convertire/migrare automaticamente un vecchio consenso binario (`v2` o precedenti) nel nuovo schema per categoria: un cambio sostanziale del meccanismo di consenso richiede una nuova scelta esplicita dell'utente, non un'inferenza silenziosa.
- **Non** usare `WOConsent.save({...})` per autorizzare una categoria "di striscio" quando l'utente ha interagito con un controllo puntuale (es. "carica solo la mappa"): usa `WOConsent.grant([...])`, che tocca solo le categorie indicate.
- **Non** mostrare nel pannello o nella cookie policy una categoria/riga per uno strumento che non è realmente configurato: meglio nasconderla dinamicamente (`{% if ... %}` sull'`AppSetting` pertinente) che mostrare un controllo che non fa nulla.
- **Non** condizionare uno script di terze parti al solo `AppSetting` che lo abilita, saltando il controllo `WOConsent.has(...)`: sono due gate indipendenti, servono entrambi.
