# Assemblee dei soci

Gestione delle assemblee dei soci previste dallo Statuto (Art. 7): convocazione, ordine del giorno, check-in dei presenti, deleghe di voto, votazione elettronica per punto, verbalizzazione ed export PDF.

## Indice

- [Regole statutarie implementate](#regole-statutarie-implementate)
- [Modello dati](#modello-dati)
- [Flusso completo](#flusso-completo)
- [Permessi](#permessi)
- [Check-in: modalità disponibili](#check-in-modalità-disponibili)
- [Deleghe di voto](#deleghe-di-voto)
- [Voto per punto dell'ordine del giorno](#voto-per-punto-dellordine-del-giorno)
- [Verbale](#verbale)
- [Convocazione via PEC](#convocazione-via-pec)
- [Limiti noti](#limiti-noti)

## Regole statutarie implementate

Tutta la logica statutaria sta in `app/services/assembly_service.py`. Nessuna route calcola quorum, elettorato o esiti per conto proprio: passano sempre da lì.

### Tipo di assemblea

Ogni `Assembly` ha un solo `assembly_type`, valido per l'intera seduta (nessun quorum misto tra punti diversi della stessa seduta):

- `ordinaria`
- `modifica_statuto`
- `straordinaria_scioglimento` (scioglimento/fusione/trasformazione)

### Elettorato

Un socio ha diritto di voto per un'assemblea se, alla data della prima convocazione:

- il suo `UserProfile` più recente (`is_latest=True`) è approvato (`UserProfile.approved_clause()`: vale anche con una modifica dei dati in attesa dopo l'ammissione);
- è iscritto in modo **continuativo** da almeno 90 giorni prima di `first_call_at` (`continuous_membership_since(user) <= cutoff`, vedi sotto);
- una quota (periodo `membership_periods`) copre quella data (v1.101.0, vedi README-QUOTE-ASSOCIATIVE.md); per i profili senza periodi vale ancora `calculate_membership_expiry(membership_paid) >= first_call_at`.

`membership_paid` (data dell'ULTIMO pagamento della quota) da solo non basta a calcolare l'anzianità, perché viene sovrascritto a ogni rinnovo: un socio che rinnova puntualmente ogni anno avrebbe un `membership_paid` sempre "recente" pur avendo anni di iscrizione alle spalle. `continuous_membership_since(user)` (`app/services/assembly_service.py`) ricostruisce invece la sequenza storica dei pagamenti quota dagli `Order` pagati (`item_type='membership'`, stesso filtro di `membership_service.recalculate_user_membership`, unica fonte con lo storico reale) e stabilisce da quando l'iscrizione è ininterrotta. Due eventi azzerano l'anzianità e fanno ripartire il conteggio dei 3 mesi dal pagamento o dalla riammissione successivi:

- **decadenza automatica** (Art. 5 Statuto): più di 30 giorni tra la scadenza calcolata di un pagamento e il pagamento successivo. È un'approssimazione: lo Statuto lega la decadenza a "30 giorni dalla scadenza stabilita dall'organo di amministrazione e comunicata via e-mail", data individuale che il sistema non traccia, quindi si usa `SettingsService.calculate_membership_expiry()` + 30 giorni;
- **espulsione o dimissioni** (Art. 5) seguite da una riammissione: i pagamenti precedenti all'ultima versione del `UserProfile` con `status` in `expelled`/`resigned` non contano più, perché la riammissione è una nuova domanda di ammissione (Art. 3), anche se i pagamenti fossero ravvicinati nel tempo.

Dalla v1.101.0 la fonte è la tabella `membership_periods`: l'anzianità parte dal **giorno del pagamento** della quota, oppure dal suo inizio se è per un periodo futuro (quota dell'anno dopo pagata in anticipo), e l'uscita taglia sulla data di creazione del periodo. Gli `Order` restano la fonte solo per chi non ha periodi.

Se per l'utente non esiste alcun `Order` di quota (es. `membership_paid` impostato a mano dallo staff, casi storici pre-sistema), si ripiega su `membership_paid` del profilo corrente.

Non si usa `admin_decision_at` (data della delibera di ammissione del direttivo): l'ammissione all'associazione si perfeziona con il pagamento della quota, non con la sola decisione amministrativa. Scelta corretta il 20/09/2026, dopo aver visto che `admin_decision_at` era storicamente `NULL` per la grande maggioranza (~86%) dei soci già approvati, mentre `membership_paid` e lo storico ordini sono popolati quasi per tutti.

### Congelamento elettorato

All'apertura della seduta (`open_assembly`, transizione `convocata` → `in_corso`), l'elettorato calcolato in quel momento viene congelato in righe `AssemblyAttendee` (una per avente diritto) e il conteggio totale in `Assembly.eligible_voters_snapshot_count`. Da lì in poi:

- ammissioni/espulsioni successive non cambiano più chi ha diritto di voto per questa seduta;
- ogni soglia di quorum/maggioranza assoluta usa sempre `eligible_voters_snapshot_count`, mai una nuova query sull'elettorato live.

`open_assembly` non è idempotente: richiamarla su un'assemblea già `in_corso` solleva un `IntegrityError` sul vincolo di unicità `(assembly_id, user_id)` di `AssemblyAttendee`. Le route verificano sempre `status == 'convocata'` prima di invocarla.

Ogni `AssemblyAttendee` congela anche `is_administrator` (chi aveva il ruolo `Direttivo` al momento dell'apertura), usato per escludere dal voto sui punti che riguardano la responsabilità degli amministratori.

Allo stesso modo `open_assembly` congela in `Assembly.opened_in_first_call` se la seduta si è costituita prima o dopo l'orario di seconda convocazione (`datetime.utcnow() < second_call_at`, valutato una sola volta all'apertura). Nessun altro punto del codice deve ricalcolare questo confronto live. Senza il congelamento, una seduta aperta in prima convocazione con quorum insufficiente vedrebbe la soglia richiesta azzerarsi da sola (per `ordinaria` il quorum di seconda convocazione è 0) appena scatta l'ora della seconda convocazione indicata in agenda, senza alcun atto formale di riconvocazione. `admin.assembly_agenda_open_vote` e `admin.assembly_quorum_status` sono gli unici due consumatori e leggono sempre `assembly.opened_in_first_call`.

### Quorum costitutivo (`required_quorum`)

| Tipo assemblea | Prima convocazione | Seconda convocazione |
|---|---|---|
| `ordinaria` | 50% degli aventi diritto (arrotondato per eccesso) | nessun quorum (0) |
| `modifica_statuto` | 75% degli aventi diritto | 30% degli aventi diritto |
| `straordinaria_scioglimento` | nessuna soglia di costituzione separata (`None`) | nessuna soglia di costituzione separata (`None`) |

Per `straordinaria_scioglimento` il vincolo del 75% si applica direttamente all'esito del voto (vedi sotto), non alla costituzione della seduta.

Il conteggio presenze effettive (`effective_presence_count`) somma:

- gli `AssemblyAttendee` con `presence` diverso da `assente` (fisico o remoto);
- i `AssemblyDelegation` con delega attiva (`revoked_at IS NULL`) per questa assemblea.

Il quorum costitutivo è solo **informativo**: se non è raggiunto, nessun controllo blocca `open_voting`/`record_vote`/`close_voting`, e la decisione sulla validità della seduta resta allo staff/presidente. Per aiutarla, `admin.assembly_agenda_open_vote` mostra un `flash` di tipo `warning` non bloccante quando lo staff apre il voto su un punto e il quorum costitutivo non è ancora raggiunto (oltre alla dashboard quorum live già disponibile).

Per evitare il doppio conteggio dello stesso socio (presente E delegante), `submit_delegation` rifiuta con `ValueError` una delega sottomessa da un socio che è già `AssemblyAttendee` con `presence != 'assente'` per quella assemblea (controllo possibile solo a seduta aperta, quando questa riga esiste).

`open_voting(agenda_item)` è esclusivo: rifiuta con `ValueError` l'apertura di un punto se un ALTRO punto della stessa assemblea è già `vote_status == 'in_votazione'`. Il presidente di seduta non può aprire per errore due punti in votazione insieme: va chiuso il primo con `close_voting` prima di aprire il successivo. `admin.assembly_agenda_open_vote` mostra l'errore come `flash` di tipo `danger`.

### Esito del voto per punto (`agenda_item_outcome`)

- `ordinaria` / `modifica_statuto`: maggioranza dei voti favorevoli tra chi ha votato (favorevoli > contrari; astenuti e non votanti esclusi dal denominatore).
- `straordinaria_scioglimento`: i voti favorevoli devono essere >= 75% di **tutti** gli aventi diritto congelati (`eligible_voters_snapshot_count`), non solo dei votanti. È una soglia assoluta di Statuto, indipendente dall'affluenza.

L'esito viene calcolato senza modificare lo stato (`agenda_item_outcome`, usata anche in anteprima) e congelato su `AssemblyAgendaItem.outcome` solo alla chiusura del punto (`close_voting`); dopo non viene più ricalcolato.

### Esclusione amministratori

Un `AssemblyAgendaItem` con `excludes_administrators=True` (tipicamente "approvazione bilancio" o punti sulla responsabilità del Direttivo) esclude dal voto chiunque risulti `is_administrator=True` sullo snapshot dell'attendee, **sia il votante sia ciascun delegante che rappresenta**. `record_vote` filtra i rappresentati amministratori riga per riga (una sola query su `AssemblyAttendee` per tutti i rappresentati) invece di bloccare l'intera chiamata. Così un amministratore non può votare per interposta persona delegando un socio non amministratore, e un socio non amministratore non perde il proprio voto solo perché ha delegato un amministratore. Il `ValueError` esplicito scatta solo se dopo il filtro non resta nessun rappresentante abilitato (es. l'amministratore vota senza deleganti non amministratori).

### Deleghe di voto: regole statutarie

Limite statutario: un delegato può ricevere al **massimo 3 deleghe attive** per la stessa assemblea. Solo `submit_delegation` fa rispettare questo limite: `required_quorum`/`effective_presence_count`/`record_vote` sommano tutte le deleghe non revocate senza controlli propri.

Regole aggiuntive:

- delegante e delegato devono essere entrambi aventi diritto per quella assemblea. Prima dell'apertura della seduta (`status == 'convocata'`, quando non esiste ancora nessuna riga `AssemblyAttendee`) l'eleggibilità si verifica sull'elettorato live (`eligible_voters`), dopo l'apertura sull'elettorato congelato (`AssemblyAttendee`). La delega infatti va sottomessa nei giorni tra convocazione e seduta, non solo il giorno stesso;
- non si può delegare sé stessi;
- un delegante può avere una sola delega attiva alla volta per la stessa assemblea (`UniqueConstraint(assembly_id, delegator_user_id)` sulla tabella, valido su tutte le righe comprese quelle revocate: una delega revocata viene riusata/aggiornata, mai reinserita);
- il check-in (fisico, remoto o self) di un delegante revoca automaticamente la sua delega attiva, perché non si può essere presenti e farsi rappresentare insieme. Il check-in esiste solo a seduta aperta, quindi interagisce con le deleghe sottomesse prima dell'apertura solo dopo che questa avviene;
- **anche votare di persona revoca una delega data**: `record_vote` promuove automaticamente a `presente_remoto` la riga `AssemblyAttendee` del votante quando vota anche per sé stesso (vedi sotto), e nello stesso momento revoca un'eventuale delega ATTIVA data da lui a terzi. Senza questa revoca un delegante poteva delegare da `assente` e poi votare di persona restando contato come delega attiva, cioè il doppio conteggio che il punto seguente vuole escludere;
- in modo simmetrico, un socio già registrato presente (`AssemblyAttendee.presence != 'assente'`) non può sottomettere una nuova delega: solleva `ValueError` (a seduta aperta; prima dell'apertura la riga non esiste ancora e il controllo non si applica);
- `submit_delegation` rifiuta la sottomissione se l'assemblea non è in uno stato attivo (`status` non in `'convocata'`/`'in_corso'`). È un controllo minimo, perché oggi nessun percorso di codice imposta il terzo valore terminale documentato sul modello (`'chiusa'`).

### Voto e deleghe

Il voto è **unico**: chi vota (delegato o meno) esprime la stessa scelta per sé e per ciascun delegante che rappresenta. `record_vote` scrive una riga `AssemblyVote` per il votante e una per ciascun delegante con delega attiva (stesso `voter_user_id`/`choice`, `represented_user_id` diverso). Il conteggio quorum/esito è un semplice raggruppamento su `represented_user_id`, senza espandere le deleghe a runtime.

Non è previsto il voto differenziato per singola delega (il delegato non può votare diversamente per sé e per un suo delegante): vedi [Limiti noti](#limiti-noti).

Se chi vota ha già votato su quel punto (per sé o per un delegante), il voto viene sovrascritto: prima della chiusura del punto non c'è vincolo di immutabilità.

## Modello dati

| Tabella | Scopo |
|---|---|
| `assemblies` | Un'assemblea: tipo, stato (`convocata`/`in_corso`/`chiusa`), luogo, date di prima/seconda convocazione, modalità di check-in, testo di convocazione, snapshot elettorato |
| `assembly_agenda_items` | Punti all'ordine del giorno: titolo, descrizione, flag `excludes_administrators`, stato voto (`non_aperto`/`in_votazione`/`chiuso`), esito congelato |
| `assembly_attendees` | Un avente diritto congelato all'apertura: presenza (`assente`/`presente_fisico`/`presente_remoto`), chi ha fatto il check-in, flag amministratore |
| `assembly_delegations` | Una delega di voto: delegante, delegato, chi l'ha sottomessa (staff o online), data di revoca |
| `assembly_votes` | Un voto per (punto, avente diritto rappresentato): votante effettivo, rappresentato, scelta |
| `assembly_convocation_logs` | Log invio convocazione via PEC: destinatario, esito, dettaglio errore |
| `assembly_minutes` | Verbale: note della discussione, data di generazione, data di finalizzazione (oltre la quale non è più editabile) |

Vedi `app/models/assembly.py` per i vincoli completi (unique constraint, indici, cascade).

## Flusso completo

1. **Creazione** (`admin.assembly_create`, permesso `assembly.manage`): tipo, luogo, date prima/seconda convocazione, modalità di check-in (`qr` o `self`). Stato iniziale `convocata`.
2. **Ordine del giorno** (`admin.assembly_agenda_item_save`): aggiunta punti, con eventuale flag `excludes_administrators`.
3. **Testo di convocazione** (`admin.assembly_convocation_edit`): modificabile solo mentre `status == 'convocata'`. Si può generare in automatico come base di partenza (`admin.assembly_convocation_generate`, vedi sotto) e poi rifinire a mano nella stessa textarea.
4. **Invio convocazione** (`admin.assembly_send_convocation`): enqueue su coda RQ `high` (`send_convocation_job`), invio via PEC ai destinatari scelti dallo staff (vedi [Selezione destinatari](#selezione-destinatari-della-convocazione)), log per destinatario. Bloccato dopo l'apertura della seduta.
5. **Apertura seduta** (`admin.assembly_open`): congela l'elettorato in `AssemblyAttendee`, transizione a `in_corso`. Da qui la convocazione (testo/invio) non è più modificabile.
6. **Check-in**: manuale da staff, via scanner QR o self-service (a seconda di `checkin_mode`), vedi sotto.
7. **Deleghe**: online dal socio (portale) o registrate dallo staff, sempre prima o durante la seduta.
8. **Voto per punto**: apertura (`admin.assembly_agenda_open_vote`) → voto dei soci presenti/delegati (`portal_assembly.cast_vote`) → chiusura con calcolo esito (`admin.assembly_agenda_close_vote`).
9. **Dashboard quorum live** (`admin.assembly_quorum_status`, JSON): presenti+deleghe correnti, quorum richiesto e se è raggiunto, per il polling della pagina di dettaglio admin. Finché la seduta non è aperta (`status == 'convocata'`, `opened_in_first_call` ancora `None`) l'endpoint ritorna `{'not_yet_opened': true, 'quorum_reached': null, ...}` invece di calcolare un quorum fittizio. Prima della correzione `is_first_call=None` veniva letto come falsy e per `assembly_type='ordinaria'` produceva una soglia richiesta di 0, con un falso "quorum raggiunto" a zero presenti. In questo caso il template mostra il messaggio "Seduta non ancora aperta" al posto del box quorum.
10. **Verbale**: compilazione note discussione (`admin.assembly_minutes_edit`), finalizzazione irreversibile (`admin.assembly_minutes_finalize`), export PDF con presenze/deleghe/esiti (`admin.assembly_minutes_pdf`, WeasyPrint).

## Permessi

Tutte le route admin richiedono il permesso `assembly.manage` (oltre al vincolo `is_admin_or_staff()` a livello di blueprint `admin_bp`). È assegnato di default ai ruoli `Direttivo` e `Segreteria` in `init-setup.py`.

Le route lato socio (`portal_assembly`) richiedono `@login_required` **e**, in modo esplicito in ogni route, che l'utente corrente sia un `AssemblyAttendee` per quella specifica assemblea (`_require_attendee`, 403 se non lo è). Il solo login non basta, per evitare IDOR su assemblee/punti di altri.

## Check-in: modalità disponibili

`Assembly.checkin_mode` stabilisce quale check-in self-service è disponibile al socio; lo staff può **sempre** fare il check-in manuale, qualunque sia la modalità:

- **`qr`**: route `POST /admin/assembly/<id>/checkin/qr`. Accetta il `card_token` del tesserato (16 caratteri, colonna su `UserProfile`, lo stesso identificatore inciso sul badge fisico/QR del socio) e lo traduce nel check-in `presente_fisico` per l'assemblea indicata. In UI: la pagina di dettaglio staff (`app/templates/admin/assembly/detail.html`), a seduta aperta (`status == 'in_corso'`), ha un pulsante "Scanner QR" che apre un modale con lo stesso componente `html5-qrcode` vendorizzato già usato per il check-in eventi (`app/static/vendor/html5-qrcode/`). Alla lettura di un QR il testo decodificato viene inviato come `card_token` con una `fetch` POST (con `X-CSRFToken` letto dal meta tag globale) alla route, che risponde in JSON.
- **`self`**: il socio registra da solo la propria presenza dal portale (`POST /assembly/<id>/checkin`, presenza `presente_remoto`). Con `checkin_mode != 'self'` la route rifiuta con 403.
- **Check-in manuale staff** (`admin.assembly_checkin_manual`): sempre disponibile, indipendentemente da `checkin_mode`; lo staff sceglie esplicitamente `presente_fisico`/`presente_remoto`. In UI: la stessa sezione della pagina di dettaglio elenca ogni avente diritto (`AssemblyAttendee`) con la presenza corrente. Per chi è ancora `assente` compare un form con due radio button (Fisico/Remoto, default Fisico) e il pulsante "Segna presente", che invoca la route per l'utente di quella riga. Chi è già presente non ha il form: dall'interfaccia non si correggono presenze già registrate, si può farlo solo con una chiamata diretta se mai servisse.

Con la modalità di default `qr` (nessun self-checkin da remoto per il socio), il caso **abituale** del socio che partecipa da remoto senza passare dal check-in manuale/QR lo gestisce `record_vote`. Quando il socio vota per sé stesso (non come semplice delegato che vota solo per deleganti altrui) e la sua riga `AssemblyAttendee` è ancora `assente`, la riga viene promossa automaticamente a `presente_remoto` prima di registrare il voto: votare dimostra la presenza. I deleganti rappresentati non vengono mai promossi; cambia solo la presenza del votante che interagisce davvero col sistema. Nello stesso momento viene revocata un'eventuale delega ATTIVA data dal votante a un terzo (stesso pattern del check-in, vedi [Deleghe di voto: regole statutarie](#deleghe-di-voto-regole-statutarie)); senza questa revoca il votante risulterebbe sia presente sia delegante nel quorum costitutivo.

## Deleghe di voto

Vedi [Regole statutarie implementate](#regole-statutarie-implementate). Una delega può essere sottomessa:

- online dal delegante stesso, dal portale (`portal_assembly.submit_delegation_route`). È **accessibile anche prima dell'apertura della seduta** (`status == 'convocata'`), nella finestra tra convocazione e assemblea in cui lo Statuto prevede che la delega venga data; a seduta aperta il comportamento è lo stesso, ma la verifica avviene sull'elettorato congelato (`AssemblyAttendee`) invece che live. Il form chiede il **numero tessera** (`UserProfile.id_member`, 8 cifre, stampato sul badge fisico del socio) e non `User.id` (mai mostrato ai soci in nessuna pagina del sito). La route lo risolve con `UserProfile.query.filter_by(id_member=..., is_latest=True).first()` e, se non esiste, mostra l'errore "Numero tessera non trovato." senza eccezioni. Non c'è nuovo rischio IDOR: `id_member` è pubblico per definizione (vedi `README-GDPR.md`/CLAUDE.md), quindi risolverlo da un form pubblico è sicuro quanto lo era `User.id`;
- dallo staff per conto di un socio (`admin.assembly_delegation_manual`, `POST /admin/assembly/<id>/delegation/manual`, form nella pagina di dettaglio staff), **sempre disponibile** qualunque sia lo stato della seduta, per deleghe cartacee presentate di persona o via email. Imposta `submitted_by_staff_id` a chi la registra. Gli stessi controlli statutari di `submit_delegation` (eleggibilità, massimo 3 deleghe per delegato, niente auto-delega, niente delega se già presente) valgono chiunque la sottometta.

La pagina di dettaglio staff elenca anche le deleghe attive dell'assemblea (delegante → delegato) e segnala con un badge quelle inserite dallo staff.

## Voto per punto dell'ordine del giorno

Il socio vota dal portale con un polling leggero (`GET /assembly/<id>/agenda/<item_id>/status`) che rileva apertura e chiusura del punto senza SSE/WebSocket (limite noto dell'infrastruttura Gunicorn `gthread`, già documentato in `README-NOTIFICHE.md`). Il voto (`POST /assembly/<id>/agenda/<item_id>/vote`) usa sempre `current_user` come votante: dal form non si può indicare un `represented_user_id` arbitrario, perché `record_vote` ricava i rappresentati dalle deleghe attive del votante lato server.

## Verbale

- Le note della discussione sono sanitizzate come ogni altro contenuto HTML editoriale del progetto (`sanitize_content_with_embeds`).
- Una volta finalizzato (`finalized_at` valorizzato), il verbale non è più modificabile e la route di modifica rifiuta la richiesta. La riga `AssemblyMinutes` viene creata solo al primo salvataggio (POST): un semplice caricamento GET della pagina non scrive nulla nel DB.
- L'export PDF (WeasyPrint) include tipo assemblea, date di convocazione, ordine del giorno con esiti, elenco presenze (chi, come), deleghe attive (delegante → delegato, con l'annotazione "(inserita da staff)" quando `submitted_by_staff_id` è valorizzato, come il badge della vista admin live) e le note.
- **Snapshot presenze/deleghe alla finalizzazione**: `admin.assembly_minutes_finalize` congela lo stato corrente delle presenze (`AssemblyAttendee` con `presence != 'assente'`) e delle deleghe attive (`AssemblyDelegation` con `revoked_at IS NULL`) in `AssemblyMinutes.attendees_snapshot`/`delegations_snapshot` (JSON, stesso pattern di `Receipt.issuer_data`), compreso `submitted_by_staff_id` per ogni delega. Dopo la finalizzazione `admin.assembly_minutes_pdf` usa **sempre** questo snapshot, mai una nuova query. Una delega revocata dopo la finalizzazione (es. il delegante arriva tardi e fa check-in di persona) resta nel PDF, perché ha già prodotto voti conteggiati nell'esito congelato. Per un verbale ancora in bozza (`finalized_at` nullo) il PDF resta live, come anteprima.

## Testo di convocazione: generazione automatica

`generate_convocation_text(assembly)` (`app/services/assembly_service.py`) genera un testo formale in italiano (testo semplice, non HTML) dai dati dell'assemblea:

- Tipo assemblea tradotto in dicitura leggibile (`ASSEMBLY_TYPE_LABELS`: `ordinaria` → "Assemblea Ordinaria dei Soci", `modifica_statuto` → "Assemblea Straordinaria per Modifica dello Statuto", `straordinaria_scioglimento` → "Assemblea Straordinaria per Scioglimento").
- Luogo, data/ora di prima e seconda convocazione (formattate `%d/%m/%Y alle %H:%M`).
- Ordine del giorno numerato, dai titoli di `assembly.agenda_items` ordinati per `display_order`.
- La dichiarazione di ammissione del voto elettronico richiesta dallo Statuto (Art. 7), con identità del votante verificata tramite autenticazione al portale soci.

La route `POST /admin/assembly/<id>/convocation/generate` (`assembly.manage`, stesso guard `status == 'convocata'` di `assembly_convocation_edit`) valorizza `Assembly.convocation_text` con il risultato e fa commit. Il testo generato **resta modificabile a mano** nella stessa textarea: è una base di partenza, perché lo staff può voler rifinire luogo, date e dettagli della singola seduta.

Prima dell'invio (`admin.assembly_send_convocation`) un controllo **non bloccante** verifica che il testo attuale contenga "voto elettronico" (case-insensitive, substring semplice); se manca mostra un flash "warning" ma non impedisce l'invio. Lo staff può aver formulato la dichiarazione con parole diverse e resta responsabile della conformità statutaria del testo finale.

## Convocazione via PEC

L'invio usa un account SMTP **separato** da Flask-Mail (credenziali dedicate `PEC_SMTP_HOST`/`PEC_SMTP_PORT`/`PEC_USERNAME`/`PEC_PASSWORD`/`PEC_FROM_ADDRESS` in `AppSetting`, invio diretto con `smtplib`): la casella PEC è un servizio a sé e non va mescolata con la configurazione condivisa della posta transazionale ordinaria.

L'invio è accodato su RQ `high` (`send_convocation_job(assembly_id, recipient_ids)`) e produce un `AssemblyConvocationLog` per ciascun destinatario scelto (esito `inviata`/`errore`/`non_raggiungibile`, dettaglio errore). Il destinatario è l'indirizzo email registrato dell'utente (`User.email`), non un campo PEC dedicato per socio.

Il log si consulta dalla pagina di dettaglio staff (`admin/assembly/detail.html`, sezione "Log invii convocazione"): destinatario, indirizzo PEC, esito, dettaglio errore e data di invio, dal più recente.

### Selezione destinatari della convocazione

Chi riceve l'EMAIL di convocazione lo sceglie lo staff al momento dell'invio, con **lo stesso meccanismo di selezione destinatari** di `/admin/communications/notify` (e dei broadcast Email/Telegram): `_apply_target_filter` (`app/blueprints/admin/communications.py`), stesso set di `target_type` (`single`, `all`, `p_role`, `staff`, `verified`, `approved`, `membership_valid`, `membership_expired`, `event_upcoming`, `event_past`). Il selettore UI è un componente Jinja riusabile (`app/templates/admin/_target_audience_selector.html`, `{% include %}` con select, sotto-form e JS di ricerca utente/popolamento eventi), incluso sia in `admin/communications_notify.html` sia nella sezione Convocazione di `admin/assembly/detail.html`: stesso markup, stesso comportamento JS, un solo punto di manutenzione. Il default preselezionato per la convocazione è `membership_valid` ("Tutti i Soci con Quota Associativa VALIDA"), applicato anche se lo staff invia il form senza selezionare nulla (backward-compat).

Il filtro "Eventi e Biglietti" (`event_upcoming`/`event_past`) resta nella select per coerenza col componente riusato, ma la pagina di convocazione assemblea non popola le liste evento (poco significative per una comunicazione ai soci). Se lo si seleziona compare una select evento vuota e il submit viene bloccato dal messaggio d'errore standard di `_apply_target_filter` ("Seleziona un evento.").

**Permesso dedicato per l'invio massivo** (corretto in revisione, v1.21.1): inviare a un `target_type` diverso da `single` richiede il permesso `assembly.send_broadcast` (assegnato solo al Direttivo in `init-setup.py`), oltre al base `assembly.manage` che gestisce l'assemblea. È lo stesso pattern di Email/Telegram/Notifiche (`mail.send_global`/`telegram.send_global_msg`/`notifications.send_global`). Senza questo permesso la Segreteria (che ha `assembly.manage` ma non il broadcast) può convocare un solo socio alla volta: l'UI nasconde le opzioni di invio massivo (stesso `is_global_allowed` di `communications_notify.html`) e la route le rifiuta comunque lato server.

**Separazione dal diritto di voto**: la selezione destinatari della convocazione (`_apply_target_filter`, sopra) e il calcolo di chi ha DIRITTO DI VOTO (`eligible_voters(assembly)`, vedi [Elettorato](#elettorato)) sono **due funzioni del tutto indipendenti**, per scelta. `send_convocation_job` non chiama più `eligible_voters()`: riceve `recipient_ids` già risolti dalla route e invia solo a quelli. Un socio può avere pieno diritto di voto statutario e non ricevere la PEC (se lo staff sceglie un target diverso, es. un singolo utente o un ruolo vetrina), e un destinatario della convocazione può non avere alcun diritto di voto (es. `target_type='all'` include anche soci con tessera scaduta). Il diritto di voto effettivo resta calcolato **solo** da `eligible_voters(assembly)` all'apertura della seduta (`open_assembly`), e questa funzionalità non lo cambia.

## Limiti noti

- **Nessuna lettura automatica delle ricevute PEC**: il sistema registra solo l'invio (accettato dal server SMTP) e l'esito nel log. Le ricevute di accettazione/consegna PEC vanno controllate a mano sulla webmail dedicata; non c'è integrazione IMAP.
- **Nessun voto differenziato per singola delega**: chi vota (per sé o come delegato) esprime un'unica scelta, applicata automaticamente a tutti i deleganti che rappresenta. Non si può votare "favorevole" per sé e "contrario" per un delegante specifico.
- **Nessun quorum misto nella stessa seduta**: `assembly_type` è unico per l'intera assemblea. Punti con soglie statutarie diverse (es. un punto ordinario e uno di modifica statutaria) richiedono due assemblee separate; non si possono gestire due tipi di quorum in un'unica seduta.
- **Selettore destinatari della convocazione, filtro eventi non popolato**: il componente riusabile (`_target_audience_selector.html`) espone anche `target_type='event_upcoming'/'event_past'`, ma la pagina di convocazione assemblea non passa liste eventi (poco significative per una comunicazione ai soci). Selezionarlo mostra una select evento vuota e il submit viene bloccato dal messaggio d'errore standard ("Seleziona un evento."), senza crash.
