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

Il portale usa cookie tecnici (sempre attivi) più alcuni strumenti facoltativi di terze parti (mappa, analytics): per obbligo GDPR/ePrivacy questi ultimi non possono partire senza un consenso esplicito dell'utente. Il consenso è **granulare per categoria** - si può autorizzare "Esperienza" senza toccare "Misurazione" e viceversa, non è un interruttore unico tutto/niente.

Non è un cancella-cookie generico né un blocco a livello di rete, ma un meccanismo client-side: decide se iniettare lo `<script>` di un dato strumento guardando una preferenza salvata in `localStorage`. Sono gli strumenti stessi, leggendo quella preferenza, a doverla rispettare - uno nuovo aggiunto senza il controllo corrispondente (vedi [sezione 6](#come-aggiungere-un-nuovo-strumento-o-categoria)) parte senza consenso, violando il principio "opt-in prima del tracciamento".

---

## Categorie e schema di consenso

Le categorie ricalcano un modello diffuso nel settore (necessari/funzionalità/esperienza/misurazione/marketing), con testi scritti su misura per il progetto:

| Categoria | Sempre mostrata? | Cosa copre oggi | Toggle disattivabile |
|---|---|---|---|
| **Necessari** | Sì | Sessione, CSRF, 2FA "ricorda dispositivo", cookie antifrode di Stripe | No - sempre attiva, switch disabilitato in UI |
| **Funzionalità** | Solo se in uso | Nessuno strumento attualmente la usa | - |
| **Esperienza** | Sì | Mappa Google Maps nella pagina di dettaglio evento | Sì |
| **Misurazione** | Solo se `GA4_MEASUREMENT_ID` o `CLARITY_PROJECT_ID` sono configurati | Google Analytics 4, Microsoft Clarity | Sì |
| **Marketing** | Solo se in uso | Nessuno strumento attualmente la usa | - |

Una categoria compare nel pannello preferenze e nella cookie policy **solo se ha almeno uno strumento realmente configurato** - evitare di mostrare un interruttore che non controlla nulla è una scelta deliberata, non un'omissione.

**Storage**: `localStorage`, chiave `connet_cookie_consent_v3`, valore JSON:

```json
{ "necessary": true, "functionality": false, "experience": false, "measurement": false, "marketing": false }
```

`necessary` è sempre `true` e non richiede scelta. Le versioni precedenti della chiave (`connet_cookie_consent_v2` e più vecchie, un flag binario `"all"`/`"essential"`) sono ignorate: un cambio di versione della chiave è intenzionale ogni volta che il meccanismo di consenso cambia in modo sostanziale, e forza tutti gli utenti a rivedere la scelta con la nuova UI - non va "migrata" silenziosamente convertendo il vecchio valore.

### Helper condiviso `window.WOConsent`

Definito in cima all'`<head>` di `base.html`, prima di qualunque script condizionato al consenso:

```js
window.WOConsent.get()               // oggetto corrente o null se l'utente non ha ancora scelto
window.WOConsent.has('measurement')  // true/false per una singola categoria
window.WOConsent.save({...})         // scrive l'intero oggetto (necessary forzato a true)
window.WOConsent.grant(['experience']) // autorizza SOLO le categorie indicate, senza toccare le altre
```

`grant()` è pensato per i casi in cui l'utente accetta una singola categoria da un punto puntuale della UI (es. il bottone "Carica mappa" sotto una mappa non ancora caricata) - **non** deve mai impostare anche le altre categorie. Un bug corretto nella prima versione di questo meccanismo era proprio questo: un bottone "carica solo la mappa" impostava il consenso globale ad "tutto accettato", accettando implicitamente anche gli analytics.

---

## UI: banner e pannello preferenze

Entrambi vivono in `app/templates/base.html`:

- **Banner** (`#gdpr-cookie-banner`): barra fissa in basso, mostrata se `WOConsent.get()` è `null` (nessuna scelta salvata). Tre pulsanti: **Personalizza** (apre il pannello), **Rifiuta tutto**, **Accetta tutto**.
- **Pannello preferenze** (`#cookieDetailsModal`, Bootstrap modal): una card per categoria attiva, con switch (`form-check form-switch`) e descrizione. In fondo: **Rifiuta tutto** / **Accetta tutto** / **Salva le preferenze** (quest'ultimo legge lo stato corrente degli switch). Link alla [cookie policy completa](#pagina-pubblica-cookie-policy).
- **Riapertura**: il link "Gestisci cookie" nel footer non cancella la scelta salvata - riapre il pannello (`bootstrap.Modal.getOrCreateInstance(...).show()`, **mai** `new bootstrap.Modal()`) precompilato con i valori correnti, tramite l'evento `show.bs.modal` che richiama `syncSwitchesFromStorage()`.
- Tutti i pulsanti che salvano una scelta fanno subito `location.reload()`: è il modo più semplice per far ripartire (o bloccare) gli script condizionati in `<head>` con lo stato aggiornato, evitando di gestire lato client l'iniezione/rimozione dinamica di ogni singolo strumento.

---

## Come i singoli strumenti leggono il consenso

| Strumento | File | Categoria | Come è gated |
|---|---|---|---|
| Google Analytics 4 | `app/templates/base.html` (head) | `measurement` | `if (!window.WOConsent.has('measurement')) return;` prima di iniettare `gtag.js` |
| Microsoft Clarity | `app/templates/base.html` (head) | `measurement` | Stesso gate di GA4, prima del tag ufficiale Clarity |
| Google Maps (mappa evento) | `app/templates/events/_event_header.html` | `experience` | Al load pagina: `if (window.WOConsent.has('experience')) loadAllMaps();`. Il bottone "Carica mappa" per-singola-mappa chiama `WOConsent.grant(['experience'])`, mai un consenso più ampio |

Entrambi GA4 e Clarity sono **anche** condizionati a una `AppSetting` (`GA4_MEASUREMENT_ID`, `CLARITY_PROJECT_ID` - vedi Admin → Impostazioni → tab Analytics): se l'ID non è configurato lo script non viene nemmeno emesso nel markup, indipendentemente dal consenso. I due controlli sono indipendenti e vanno entrambi soddisfatti.

---

## Pagina pubblica /cookie-policy

Route `shop.cookie_policy` (`app/blueprints/shop.py`), template `app/templates/cookie_policy.html`. Contenuto:

- Titolare del trattamento (letto dagli `AppSetting` `ISSUER_*`, stessi usati nel footer e nelle ricevute).
- Una sezione per categoria attiva, con tabella per singolo strumento: nome tecnico, fornitore, durata, finalità.
- Le sezioni "Misurazione" (e le singole righe GA4/Clarity al suo interno) compaiono solo se il relativo `AppSetting` è configurato - stessa logica di visibilità condizionale del pannello preferenze, per non documentare uno strumento che di fatto non gira.
- Un bottone in cima che riapre `#cookieDetailsModal` (stesso markup/JS di `base.html`, dato che la pagina estende `base.html`).

Linkata da: pannello preferenze (`base.html`), footer (`base.html`), sitemap (`shop.sitemap_pages_xml`) e `llms.txt` (`shop.llms_txt`).

> GA4 e Microsoft Clarity - gli unici due strumenti oggi nella categoria "Misurazione" - sono documentati anche in [`README-SEO.md`](README-SEO.md#analytics-google-analytics-4--microsoft-clarity) dal lato opposto: quali `AppSetting` li abilitano. Questo documento resta l'unica fonte per il meccanismo di consenso in sé.

---

## Come aggiungere un nuovo strumento o categoria

1. **Se lo strumento appartiene a una categoria già esistente** (es. un nuovo tool di misurazione oltre GA4/Clarity):
   - Aggiungi l'`AppSetting` che lo abilita/disabilita (segui il pattern `CLARITY_PROJECT_ID` in `init-setup.py`).
   - Nel blocco `<script>` condizionato in `base.html`, apri con `if (!window.WOConsent.has('<categoria>')) return;` prima di iniettare qualunque cosa tocchi rete/cookie di terze parti.
   - Aggiungi la riga corrispondente nella tabella della categoria in `cookie_policy.html`, dentro il blocco `{% if ... %}` che already condiziona quella categoria.
2. **Se serve una categoria nuova** (es. "Marketing" con il primo strumento reale):
   - Aggiungi la card nel pannello preferenze (`base.html`, dentro `#cookieDetailsModal`) con un `{% if has_<categoria>_trackers %}` calcolato dagli `AppSetting` pertinenti, sul modello di `has_measurement_trackers`.
   - Aggiungi `'<categoria>'` all'array `ALL_CATEGORIES` nello script di `base.html` (serve a `syncSwitchesFromStorage`/`saveFromSwitches`/`acceptAll`/`rejectAll` per includerla).
   - Aggiungi la sezione corrispondente in `cookie_policy.html`.
   - `window.WOConsent.DEFAULTS` in `base.html` (head) deve includere la nuova chiave con default `false`.
3. **Mai** far partire uno script di terze parti solo perché un `AppSetting` è valorizzato: il gate sul consenso è sempre il primo controllo nel blocco, prima di qualunque altra condizione.

---

## File coinvolti

| File | Ruolo |
|---|---|
| `app/templates/base.html` | Helper `WOConsent`, banner, pannello preferenze, script GA4/Clarity, JS di gestione consenso |
| `app/templates/events/_event_header.html` | Iniezione mappa Google Maps condizionata alla categoria `experience` |
| `app/templates/cookie_policy.html` | Pagina pubblica di dettaglio per categoria/strumento |
| `app/blueprints/shop.py` | Route `/cookie-policy`, voce in `sitemap.xml` e in `llms.txt` |
| `app/blueprints/admin/settings.py`, `init-setup.py` | `AppSetting` che abilitano i singoli strumenti (`GA4_MEASUREMENT_ID`, `CLARITY_PROJECT_ID`) - tab Analytics |

---

## Errori da evitare

- **Non** convertire/migrare automaticamente un vecchio consenso binario (`v2` o precedenti) nel nuovo schema per categoria: un cambio sostanziale del meccanismo di consenso richiede una nuova scelta esplicita dell'utente, non un'inferenza silenziosa.
- **Non** usare `WOConsent.save({...})` per autorizzare una categoria "di striscio" quando l'utente ha interagito con un controllo puntuale (es. "carica solo la mappa"): usa `WOConsent.grant([...])`, che tocca solo le categorie indicate.
- **Non** mostrare nel pannello o nella cookie policy una categoria/riga per uno strumento che non è realmente configurato: meglio nasconderla dinamicamente (`{% if ... %}` sull'`AppSetting` pertinente) che mostrare un controllo che non fa nulla.
- **Non** condizionare uno script di terze parti al solo `AppSetting` che lo abilita, saltando il controllo `WOConsent.has(...)`: sono due gate indipendenti, servono entrambi.
