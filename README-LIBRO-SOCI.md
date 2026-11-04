# Libro Soci

Elenco storico completo dei soci previsto dallo Statuto (Art. 14): registro degli associati con stato di iscrizione calcolato, anzianità continuativa, ricerca/filtri, dettaglio cronologico per socio ed export PDF/Excel con log di audit obbligatorio.

## Indice

- [Scopo](#scopo)
- [Route](#route)
- [Stato calcolato del socio](#stato-calcolato-del-socio)
- [Anzianità (`since`)](#anzianità-since)
- [Cronologia per socio](#cronologia-per-socio)
- [Audit](#audit)
- [Permessi](#permessi)
- [Export](#export)
- [Limiti noti](#limiti-noti)

## Scopo

L'art. 14 dello Statuto impone la tenuta di un libro degli associati, consultabile dagli organi sociali. Il modulo mostra ad admin/staff un elenco unico e sempre aggiornato di tutti gli utenti che sono stati `approved` almeno una volta (storico completo, compresi i soci non più attivi), con lo stato di iscrizione corrente, filtri per stato/ruolo/nome e uno storico eventi (ammissione, rinnovi, dimissioni/espulsione, riammissione) per ciascun socio.

Nessuna nuova tabella: tutto è calcolato a runtime da `User`/`UserProfile`/`Order` già esistenti (`app/services/members_registry_service.py`).

## Route

Tutte sotto `admin_bp`, prefisso `/admin`:

| Route | Metodo | Funzione |
|---|---|---|
| `/admin/libro-soci` | GET | Elenco soci con filtri (`status`, `role`, `search` in query string) |
| `/admin/libro-soci/<user_id>` | GET | Dettaglio/cronologia di un singolo socio |
| `/admin/libro-soci/export` | POST | Export PDF o Excel dell'elenco filtrato (`formato=pdf|xlsx`, `motivo` obbligatorio) |

Blueprint file: `app/blueprints/admin/members_registry.py`. Template: `app/templates/admin/members_registry.html` (elenco), `members_registry_detail.html` (cronologia), `members_registry_pdf.html` (layout export PDF).

## Stato calcolato del socio

`compute_member_status(profile)` (`app/services/members_registry_service.py`) non legge il campo grezzo `UserProfile.status` direttamente: un profilo `approved` resta tale per sempre nel DB anche con tessera scaduta da anni (nel sistema non esiste una decadenza automatica che riscriva lo status). Il modulo distingue quindi 4 stati calcolati:

| Stato | Condizione |
|---|---|
| `attivo` | `status='approved'` e una quota (`membership_periods`) copre oggi (v1.101.0; per i profili senza periodi vale `calculate_membership_expiry(membership_paid)` >= oggi) |
| `quota_scaduta` | `status='approved'` ma tessera scaduta, oppure nessun `membership_paid` registrato |
| `dimesso` | `status='resigned'` |
| `espulso` | `status='expelled'` |

Per `dimesso`/`espulso` la data di uscita mostrata è `profile.created_at.date()` del profilo che ha registrato la dimissione/espulsione (la versione del `UserProfile` che ha causato la transizione, non la data corrente).

La distinzione tra stato grezzo e stato calcolato è la stessa usata da `eligible_voters()` e descritta in `README-ASSEMBLEE.md`, insieme ai motivi per cui `membership_paid` da solo non è un indicatore attendibile di iscrizione e per cui si riusa `SettingsService.calculate_membership_expiry`. Il Libro Soci richiama quella logica senza duplicarla.

## Anzianità (`since`)

Il campo `since` di ogni riga (`registry_entries`) è `continuous_membership_since(user)`, la stessa funzione di `app/services/assembly_service.py` usata per calcolare l'elettorato assembleare: ricostruisce l'anzianità ininterrotta dallo storico `Order` pagati di tipo quota, azzerata da decadenza automatica o da espulsione/dimissioni seguite da riammissione. La funzione è riusata così com'è; la logica completa è in `README-ASSEMBLEE.md` (sezione "Elettorato").

## Cronologia per socio

`member_timeline(user_id)` produce una sequenza di eventi leggibili per la vista di dettaglio, riusando gli stessi snapshot `UserProfile` e lo stesso storico `Order` di `continuous_membership_since`, presentati come eventi invece che come diff campo-per-campo:

- `ammissione`: primo `UserProfile` con `status='approved'`;
- `rinnovo`: ogni pagamento quota successivo al primo (il primo pagamento è parte dell'ammissione, non un rinnovo separato);
- `dimesso` / `espulso`: transizione a `status` `resigned`/`expelled`, con il motivo (`admin_rejection_reason`) se presente;
- `riammissione`: nuovo `status='approved'` che segue cronologicamente un evento `dimesso`/`espulso`.

La vista è solo descrittiva: gli errori anagrafici (nome, dati fiscali, ecc.) si correggono dalla cronologia campo per campo già presente in `admin/users.py` (`user_detail_history`), che questo modulo non tocca.

## Audit

Due log distinti, entrambi via `log_system_action` (`app/services/__init__.py`), nessuna tabella nuova:

- Vista elenco (`members_registry.view`): loggata silenziosamente, una sola volta per sessione browser (`session['members_registry_logged']`), per non generare una riga di audit a ogni refresh/paginazione/cambio filtro nella stessa sessione di lavoro. Registra i filtri applicati al primo accesso.
- Export (`members_registry.export`): loggato sempre, a ogni singola richiesta, senza il limite "una volta a sessione" della vista, perché un export porta dati fuori dal sistema e va tracciato individualmente. Se il campo `motivo` è vuoto la route rifiuta l'export con un `flash` di tipo `warning`: la motivazione è **obbligatoria** ed è registrata nel log insieme al formato scelto e ai filtri applicati.

## Permessi

Permesso dedicato `members_registry.view` (`@permission_required('members_registry.view')` sulle tre route), introdotto il 21/09/2026 al posto del riuso iniziale di `user.manage`/`user.data.view`. È una scelta esplicita del maintainer: `user.data.view` è condiviso da troppi ruoli operativi (Cassa, Check-in, First Aid, Security, Coordinazione HR), che lo hanno solo per leggere con motivazione GDPR un singolo profilo (es. allo scanner QR) e non per sfogliare l'intero registro soci; riusarlo avrebbe aperto il Libro Soci a staff che non deve accedervi. Il permesso è assegnato di default a `Direttivo` e `Segreteria` (Admin lo vede comunque via `admin.all`). Gli altri ruoli che hanno `user.data.view` (Cassa, Check-in, First Aid, Security, Coordinazione HR) non lo hanno: se serve va assegnato esplicitamente da Admin > Utenti > Ruoli.

Il gate GDPR generico di `admin/__init__.py::restrict_admin_access` (`_DATA_ACCESS_ENDPOINTS`) tratta `members_registry_detail` in modo diverso dagli altri endpoint dati-privati: chi ha `members_registry.view` vede il dettaglio liberamente (loggato silenziosamente, una volta a sessione per socio, come `user.manage`), mai con il prompt di motivazione pensato per `user.data.view`. Chi ha solo `user.data.view` (senza `members_registry.view`/`user.manage`/`admin.all`) non ha accesso al Libro Soci, nemmeno con motivazione: la route lo respinge direttamente.

## Export

- PDF: `HTML(string=...).write_pdf()` (WeasyPrint, la libreria già usata per ricevute/verbali/badge; nessuna nuova dipendenza). Template dedicato `members_registry_pdf.html`, layout tabellare semplice (numero socio, nome, iscritto da, stato, data uscita).
- Excel: `build_members_registry_excel(entries)` (`app/excel_service.py`, openpyxl, dipendenza già presente). Stesse colonne del PDF.

Entrambi i formati esportano l'elenco filtrato con gli stessi parametri (`status`/`role`/`search`) passati dal form della pagina elenco, non l'intero registro.

## Limiti noti

- Nel sistema non esiste una vera decadenza automatica: lo stato `attivo`/`quota_scaduta` è ricalcolato a ogni richiesta e mai salvato. Un socio con tessera scaduta resta `approved` nel DB per sempre; lo stato effettivo del Libro Soci esiste solo come vista calcolata.
- La cronologia è in sola lettura: `member_timeline` non permette correzioni; per errori sui dati anagrafici storici si passa da `admin/users.py`.
- L'export è ancora sincrono: `registry_entries` non è più N+1 (vedi sotto), ma il PDF/Excel viene generato dentro la richiesta HTTP, non sulla coda RQ `low`. Da spostare su `enqueue_bulk_job` (stesso pattern dell'export PDF in `admin/runts.py`) se il registro cresce abbastanza da rendere l'export lento.

### Ottimizzazione query e paginazione (21/09/2026)

`registry_entries` (`app/services/members_registry_service.py`) era O(n) sul numero di soci: una query separata per ruoli di partecipazione e una per lo storico ordini (anzianità) per ogni profilo nel loop. Modifiche:

- `profiles` caricato con `joinedload(UserProfile.user)` + `joinedload(UserProfile.participation_roles)`: niente più una query per profilo per leggere `user`/ruoli.
- L'anzianità (`since`) calcolata in blocco da `bulk_continuous_membership_since(user_ids)` (`app/services/assembly_service.py`), non più da `continuous_membership_since(user)` chiamata una volta per socio nel loop.
- La logica di calcolo pura (nessuna query) è stata estratta in `_continuous_membership_since_core(payment_dates, exit_cutoff, fallback)`, condivisa dalla versione singola (`continuous_membership_since`) e da quella bulk: stesso comportamento, una sola implementazione.
- Lo storico ordini di pagamento quota condiviso tra `continuous_membership_since`/`bulk_continuous_membership_since` e `member_timeline` è ora un'unica funzione (`paid_membership_orders(user_id)` / `_paid_membership_orders_bulk(user_ids)`), non più duplicato tra i due file.

Risultato: poche query in tutto, indipendentemente dal numero di soci (non più O(n)).

Paginazione dell'elenco (`/admin/libro-soci`, `page` in query string, 50 righe a pagina, come in `admin/audit.py`): applicata in memoria sull'elenco già filtrato, perché `registry_entries` restituisce dict calcolati da stato/nome e non una `Query` SQLAlchemy, e un `.paginate()` diretto richiederebbe di duplicare quella logica nel WHERE. L'export PDF/Excel non è paginato: copre sempre l'intero elenco filtrato, perché serve a estrarre tutti i dati e non solo la pagina visualizzata.
