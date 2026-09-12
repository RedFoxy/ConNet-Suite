# Anonimizzazione GDPR (Diritto all'Oblio) - Documentazione Tecnica

*[Read in English](README-GDPR_EN.md)*

## Indice

1. [Cos'è e perché](#cosè-e-perché)
2. [Quadro giuridico: cosa si può cancellare e cosa no](#quadro-giuridico-cosa-si-può-cancellare-e-cosa-no)
3. [Come si usa - prassi corretta passo per passo](#come-si-usa---prassi-corretta-passo-per-passo)
4. [Cosa succede ai dati, nel dettaglio](#cosa-succede-ai-dati-nel-dettaglio)
5. [Guard rail - quando l'operazione viene rifiutata](#guard-rail---quando-loperazione-viene-rifiutata)
6. [Allegati alla richiesta (prova scritta, delibera CDA)](#allegati-alla-richiesta-prova-scritta-delibera-cda)
7. [Il registro GDPR - come ritrovare una persona anonimizzata](#il-registro-gdpr---come-ritrovare-una-persona-anonimizzata)
8. [Cosa NON fa](#cosa-non-fa)
9. [Permessi e audit trail](#permessi-e-audit-trail)
10. [Modelli del database coinvolti](#modelli-del-database-coinvolti)
11. [Errori operativi da evitare](#errori-operativi-da-evitare)
12. [Garanzie verificate su anonimizzazione già eseguita](#garanzie-verificate-su-anonimizzazione-già-eseguita)

---

## Cos'è e perché

Quando un socio o utente chiede la cancellazione della propria utenza e dei propri dati personali (art. 17 GDPR, diritto all'oblio), il sistema **non può cancellare tutto**: documenti fiscali, movimenti di credito e rendicontazione RUNTS devono restare per obbligo di legge o legittimo interesse. La funzionalità descritta qui gestisce questo compromesso: **anonimizza** ciò che non serve conservare, **lascia intatto** ciò che l'obbligo di legge impone di conservare, e mantiene un **registro separato e ad accesso ristretto** per poter ritrovare in futuro i record fiscali di una persona ormai anonima.

Non è un cancella-account generico. Risponde a una richiesta GDPR documentata - non serve a "ripulire" utenze inattive o doppioni.

---

## Quadro giuridico: cosa si può cancellare e cosa no

Il diritto alla cancellazione (art. 17 GDPR) non è assoluto, e nel nostro caso entra in conflitto con:

- **Obbligo di conservazione fiscale/contabile** (art. 17.3.b GDPR, art. 2220 c.c., normativa fatturazione elettronica): ordini pagati, ricevute, movimenti di credito vanno conservati **10 anni** dall'emissione.
- **Obbligo di rendicontazione al RUNTS** (D.Lgs. 117/2017, Codice del Terzo Settore): chi ha creato/chiuso una voce contabile deve restare tracciabile.
- **Legittimo interesse alla sicurezza** (art. 6.1.f GDPR): note disciplinari/di sicurezza su un utente (es. motivi di allontanamento da un evento) possono essere utili per la sicurezza futura di membri/staff, quindi non vengono cancellate insieme al resto.

**Non è previsto e non è corretto** fare un backup completo "di riserva" dei dati prima di cancellare, "nel caso servisse": sarebbe l'esatto opposto dello scopo della cancellazione, cioè duplicare i dati altrove in violazione del principio di minimizzazione (art. 5.1.c). Le uniche conservazioni legittime sono quelle elencate sopra, già previste nel sistema.

---

## Come si usa - prassi corretta passo per passo

### Prerequisiti

- Sei loggato con un account che ha il permesso `admin.all` (solo ruolo `Admin`).
- Hai un riferimento scritto della richiesta (email, ticket, messaggio) - servirà per compilare "canale/riferimento" e, idealmente, come allegato.
- Hai verificato che la persona non abbia situazioni pendenti (vedi [Guard rail](#guard-rail---quando-loperazione-viene-rifiutata)) - se le ha, vanno risolte PRIMA di procedere.

### Passi

1. Vai su `/admin/users/<id_utente>/profile`.
2. Scorri fino alla card rossa **"Zona GDPR - Diritto all'oblio"** (visibile solo con `admin.all`).
3. Clicca **"Anonimizza account (GDPR)"** → si apre un modal di conferma.
4. Compila:
   - **Canale/riferimento della richiesta** (es. "Email del 10/08/2026")
   - **Motivo/note** (es. "Richiesta esplicita di cancellazione dati via email")
   - **Username di conferma**: devi digitare l'username esatto dell'utente - il bottone resta disabilitato finché non corrisponde. Serve a evitare click accidentali su un'operazione irreversibile.
5. Clicca **"Anonimizza definitivamente"**.
6. Vieni reindirizzato alla **pagina di dettaglio** del record appena creato: da qui puoi subito allegare la richiesta scritta dell'utente e, quando disponibile, la delibera/conferma del Consiglio Direttivo (vedi [Allegati](#allegati-alla-richiesta-prova-scritta-delibera-cda)).
7. Rispondi alla persona confermando l'anonimizzazione, specificando quali categorie di dati restano conservate per obbligo di legge e per quanto tempo (10 anni per i dati fiscali).

### Se l'operazione viene rifiutata

Il flash mostra l'elenco esatto di cosa risolvere (es. "L'utente ha 1 ordine/i non finalizzato/i"). Risolvi quella situazione specifica - annulla o completa l'ordine pendente, ad esempio - e riprova. Non esiste un modo per forzare o bypassare i guard rail: è una scelta voluta, perché forzare l'operazione con situazioni pendenti aperte lascerebbe lo stato del sistema incoerente (un ordine "in corso" il cui titolare non esiste più, per dire).

---

## Cosa succede ai dati, nel dettaglio

Tutto avviene in un'unica transazione: o va tutto a buon fine, o non cambia nulla (rollback completo, incluso l'archivio già scritto su disco).

Il sistema non "sposta" mai dati da un posto a un altro, nel senso di trasferirli a terzi o fuori dal proprio database. Le operazioni possibili sono quattro: **cancella** definitivamente ciò che non serve conservare (file fisici, righe non fiscali), **anonimizza sul posto** ciò che deve restare come riga per integrità referenziale ma senza il contenuto personale, **lascia intatto** ciò che l'obbligo di legge impone, e **crea nuovo** - l'archivio ZIP, la riga di registro - dove prima non c'era nulla da spostare.

### Viene ANONIMIZZATO sul posto (la riga resta, il contenuto personale no)

- **`User`**: username → `deleted_user_<id>`, email → `deleted_user_<id>@connet.local`, password invalidata, `is_verified=False`, sessioni invalidate, ruoli rimossi, `telegram_chat_id`/dati di rimborso (`refund_iban`, `refund_iban_holder`, `refund_paypal_email`) azzerati.
- **Tutte le versioni storiche di `UserProfile`** (non solo quella attiva - c'è uno storico per via del versionamento delle domande di ammissione): nome, cognome, data di nascita, codice fiscale, indirizzo, telefono, allergie, dati pubblici del profilo (bio, foto), `card_token` (il "PIN" della tessera) → tutti azzerati o sostituiti con placeholder. `id_member` (il numero di tessera, pubblico e già stampato su badge fisici) **resta invariato di proposito**: serve a riconciliare gli scan storici dei badge, ed è un identificativo pubblico, non un segreto.

  **Garanzia di unicità, ANCHE verso utenti già anonimizzati**: `id_member` NON ha un vincolo `UNIQUE` a livello di database - è stato valutato e scartato deliberatamente, perché `UserProfile.clone_for_update()` copia di proposito lo stesso `id_member` su ogni nuova versione di profilo della stessa persona (versionamento), quindi più righe con lo stesso `id_member` per lo stesso utente sono normali. L'unicità **tra utenti diversi** è garantita a livello applicativo da `UserProfile.generate_identifiers()`, che prima di assegnare un nuovo numero controlla `UserProfile.query.filter_by(id_member=candidate).first()` su **tutte** le righe della tabella `user_profiles`, senza ALCUN filtro - né su `is_latest`, né su un eventuale stato "anonimizzato" (che non esiste come colonna). Questo significa che il numero di tessera di una persona anonimizzata resta comunque nella tabella (per design, vedi sopra) e continua a essere trovato da questo controllo esattamente come quello di un socio attivo: **non viene mai riassegnato a qualcun altro**, a prescindere dal fatto che il titolare originale sia stato anonimizzato o no. Non è una deduzione teorica: è una garanzia verificata direttamente contro il database, vedi [Garanzie verificate su anonimizzazione già eseguita](#garanzie-verificate-su-anonimizzazione-già-eseguita).
- **`EventBadge`**: campi testuali del badge (fursona, nome reale, ecc.) azzerati (i file fisici collegati vengono invece cancellati, vedi sotto).
- **`SystemLog`/`BadgeScanLog`**: l'indirizzo IP collegato all'utente viene troncato; dove l'utente compariva come "target" di un'azione staff, l'etichetta viene sostituita con l'identità già anonimizzata (mai lo username originale, per non reintrodurlo in un log a visibilità più ampia - vedi [Permessi](#permessi-e-audit-trail)).

### Viene CANCELLATO definitivamente (dato facoltativo, nessun obbligo di conservazione)

- **`UserSocial`, `Notification`**: righe cancellate.
- **File fisici del badge** (foto caricata, immagine renderizzata) e **file pubblici residui su `/static`**: ricevute PDF cache, biglietti PDF, QR code dell'evento - cancellati dal disco (sono tutte cache rigenerabili, non il documento fiscale legale).

### Viene RIGENERATO (ricostruito ex novo senza il dato personale)

- **Snapshot pubblico dei partecipanti a un evento**: se l'utente compariva con nome pubblico/username in uno snapshot HTML già generato per un evento a cui ha partecipato (come biglietto+ruolo pubblico, fursuiter, o membro di uno staff group), il file viene rigenerato leggendo i dati già anonimizzati, così il nome non compare più. Se l'utente non compariva mai con un nome (es. semplice acquirente di biglietto, sempre mostrato in forma anonima), il file non viene toccato.

### NON viene MAI toccato (obbligo di legge / legittimo interesse)

- **`Order`** (ordini): stato, importo, metodo di pagamento restano intatti - è un record contabile. Vengono azzerati solo i 3 campi di dati bancari collegati al rimborso (`refund_iban`, `refund_iban_holder`, `refund_paypal_email`), perché quelli sono un dato personale bancario, non un dato fiscale immutabile.
- **`Receipt`** (ricevute fiscali): mai modificate. Contengono lo snapshot congelato dei dati dell'acquirente al momento del pagamento - è esattamente il documento che la legge impone di conservare per 10 anni.
- **`CreditLedgerEntry`** (movimenti di credito residuo): registro append-only, mai modificato per nessun motivo.
- **`RuntsExpense`, `RuntsIncomeOverride`, `RuntsFiscalYear`**: dati di rendicontazione RUNTS.
- **`UserNote`**: note disciplinari/di sicurezza - decisione esplicita di conservarle per il legittimo interesse alla sicurezza di membri/staff futuri.

### Cosa viene generato

- Un **archivio ZIP** con tutto ciò che resta legalmente conservato relativo a quella persona (ricevute PDF, export ordini in JSON, log di sicurezza), salvato in una cartella privata del server (mai sotto `/static`, mai raggiungibile pubblicamente).
- Una riga nel **registro GDPR** (`GdprErasureRequest`) con lo username/email/member ID *originali* (prima dell'anonimizzazione) - l'unico posto dove queste informazioni sopravvivono, e solo per chi ha `admin.all`.

---

## Guard rail - quando l'operazione viene rifiutata

L'anonimizzazione viene **rifiutata** (nessuna modifica al DB) se l'utente ha, al momento della richiesta:

- Ordini in stato non finalizzato (`pending_payment`, `pending_approval`, `pending_membership`, `pending_cancellation`).
- Un blocco rimborso (`RefundLock`) attivo.
- Una domanda di ammissione/modifica profilo in corso di valutazione (stato `pending`).
- Un invito camera pendente, o è owner di una stanza con altri occupanti attivi.
- Una richiesta di trasferimento/cancellazione/cambio data/cambio tipo camera in corso.
- **È già stato anonimizzato in precedenza** (idempotenza: non si può rieseguire l'operazione due volte sullo stesso utente).
- **È l'account stesso di chi sta eseguendo l'operazione** (un admin non può anonimizzare se stesso).

Ognuna di queste condizioni va risolta manualmente prima di riprovare - non esiste un flag per bypassarle.

---

## Allegati alla richiesta (prova scritta, delibera CDA)

Dalla pagina di dettaglio del record (raggiungibile subito dopo l'esecuzione, o in qualsiasi momento successivo dal registro) puoi allegare documenti a supporto della richiesta:

- **Formati ammessi**: PDF e immagini (`pdf`, `jpg`, `jpeg`, `png`).
- **Dimensione massima**: 10 MB per file (limite globale dell'applicazione).
- Puoi allegare la **richiesta scritta originale dell'utente** (email esportata, screenshot) e, quando disponibile, la **delibera/conferma del Consiglio Direttivo** che autorizza l'operazione.
- Ogni upload/download/cancellazione di un allegato è tracciato nel registro di audit (`SystemLog`), coerentemente con il fatto che questi file contengono dati personali della persona anonimizzata.
- Gli allegati sono cancellabili (per correggere upload errati) ma non c'è un limite al numero di file per record.

Non serve allegare nulla subito: puoi tornare sulla pagina di dettaglio in qualsiasi momento futuro (es. quando arriva la delibera del CDA) per completare la documentazione.

---

## Il registro GDPR - come ritrovare una persona anonimizzata

Il menu admin (stesso punto del "Registro Attività") ha una voce **"Registro anonimizzazioni GDPR"**, raggiungibile anche direttamente da `/admin/gdpr-erasure-requests`.

- Puoi **cercare per username, email o numero di tessera (member ID) originali** della persona - sono gli unici identificativi che sopravvivono all'anonimizzazione, visibili solo a chi ha `admin.all`.
- Da ogni riga puoi aprire il **dettaglio** (dati della richiesta, allegati) e scaricare l'**archivio ZIP** con tutto ciò che resta legalmente conservato - utile se in futuro serve rispondere a una richiesta della persona stessa o dell'Agenzia delle Entrate.

Questo registro è pensato per restare **permanente**: non esiste (e non deve esistere) un modo per cancellare una riga da qui, altrimenti si perderebbe la tracciabilità che la funzionalità stessa esiste per garantire.

---

## Cosa NON fa

- Non cancella fisicamente l'account: `User`/`UserProfile` restano come righe nel DB, solo con i dati anagrafici svuotati. Non è una `DELETE`, è una sovrascrittura mirata - cancellare fisicamente romperebbe l'integrità referenziale di `Order`, `EventBadge`, `CreditLedgerEntry` e di altre tabelle che referenziano l'utente con FK `NOT NULL`.
- Le candidature libere (Dealer's Den, Panel, Volontari) restano fuori dall'operazione, perché non hanno un collegamento diretto (FK) all'utente nel database. Se la persona ha inviato una di queste candidature con i propri dati, va gestita separatamente e manualmente.
- La portabilità dei dati (art. 20 GDPR) non è gestita come funzione self-service per l'utente finale: l'archivio generato è per uso interno dello staff, non un pannello "scarica i tuoi dati" per gli utenti.
- Non parte nessuna comunicazione automatica verso la persona: rispondere alla richiesta resta un'azione manuale dello staff, sullo stesso canale con cui è arrivata.
- Non è un backup: non genera né mantiene una copia "di riserva" oltre a quanto già imposto dagli obblighi di legge (vedi sopra).

---

## Permessi e audit trail

- Tutte le route (esecuzione, registro, dettaglio, allegati) richiedono il permesso **`admin.all`** - nessuna alternativa, nessun permesso granulare più debole.
- Ogni esecuzione invia un **DM Telegram ai soli utenti con `admin.all`** (non al gruppo Staff generico) - visibilità immediata su un'operazione così delicata senza allargarla a tutto lo staff.
- Ogni accesso ai dati residui (download archivio, upload/download/cancellazione allegati) viene registrato in `SystemLog`, ma **mai con lo username/email originali** nell'etichetta - `SystemLog` è leggibile con il permesso `system.audit`, più ampio di `admin.all`, quindi l'identità pre-anonimizzazione resta visibile solo nel registro GDPR dedicato.

---

## Modelli del database coinvolti

| Modello | Ruolo |
|---|---|
| `User`, `UserProfile` | Account e dati anagrafici - anonimizzati |
| `EventBadge` | Badge evento - campi testuali anonimizzati, file fisici cancellati |
| `UserSocial`, `Notification` | Cancellati |
| `SystemLog`, `BadgeScanLog` | Audit trail - IP troncato, etichette anonimizzate dove l'utente è target |
| `Order`, `Receipt`, `CreditLedgerEntry` | Record fiscali/contabili - **mai toccati** (salvo i 3 campi bancari su `Order`) |
| `RuntsExpense`, `RuntsIncomeOverride`, `RuntsFiscalYear` | Rendicontazione RUNTS - **mai toccati** |
| `UserNote` | Note disciplinari/sicurezza - **mai toccate** |
| `GdprErasureRequest` | Registro permanente: identità originali (username/email/member ID), motivo, chi ha eseguito, path dell'archivio, `pending_physical_cleanup` (file/cartelle ancora da cancellare fisicamente, vedi sotto) |
| `GdprErasureAttachment` | Allegati al record (richiesta scritta, delibera CDA) |

Codice: `app/services_gdpr.py` (logica: guard rail, anonimizzazione, archivio, rigenerazione snapshot, `retry_pending_gdpr_cleanup()`), `app/blueprints/admin/users.py` (route), `app/telegram_service.py` (`notify_admins_telegram_alert`), `app/email_service.py` (`send_gdpr_cleanup_failed_alert`), `app/models/user.py` (`GdprErasureRequest`, `GdprErasureAttachment`), `app/cron.py` (Task 9).

---

## Resilienza a crash/interruzioni durante l'anonimizzazione

`gdpr_anonymize_user()` segue il pattern "commit-then-delete": l'anonimizzazione DB (username, email, campi profilo, ecc.) va in un unico commit atomico, e solo dopo che quel commit è andato a buon fine si tenta la cancellazione fisica dei file (avatar, cache ricevute/biglietti, QR code). In questo modo un rollback non può lasciare una colonna che punta a un file già sparito, né viceversa un file cancellato senza traccia nel DB.

Cosa succede se il processo si interrompe - crash, kill, mancanza di corrente - in ognuno dei punti possibili:

- **Prima del commit DB**: l'eccezione viene intercettata, la transazione fa rollback, l'unico artefatto fuori transazione (l'archivio ZIP appena scritto) viene rimosso. Nessun dato perso, nessun residuo.
- **Dopo il commit DB, prima/durante la cancellazione fisica**: qui entra in gioco `pending_physical_cleanup` - un elenco JSON dei file/cartelle ancora da cancellare, scritto **nella stessa transazione** del commit principale (non in un commit separato: un crash tra i due lascerebbe il residuo non tracciato). Se il processo si interrompe qui, il DB resta anonimizzato correttamente e questa colonna sopravvive come unica traccia di cosa manca - indispensabile perché, una volta anonimizzato il profilo, i nomi file originali (es. `profile.public_avatar`) non sono più ricostruibili dal DB.
- **Il Task 9 del cron** (`app/cron.py`, esegue `retry_pending_gdpr_cleanup()`) ritenta automaticamente la cancellazione per ogni riga con `pending_physical_cleanup` ancora valorizzato, e azzera la colonna quando riesce. Se il fallimento persiste anche dopo il retry (non un crash: un problema di fondo - permessi, disco pieno, filesystem in sola lettura), avvisa sia via email (`MAIL_LOGS`, con fallback automatico a `MAIL_SALES` se `MAIL_LOGS` non è configurata) sia via Telegram (canale aggregato di fine cron, lo stesso usato da tutti gli altri task).

In nessuno scenario di interruzione i dati, DB o file che siano, vengono persi in modo irrecuperabile: il caso peggiore è un residuo fisico rilevato e segnalato automaticamente, mai un residuo silenzioso.

---

## Errori operativi da evitare

- **Il campo "canale/riferimento" non è opzionale.** Serve a lasciare traccia di quando e come è arrivata la richiesta: non eseguire l'operazione senza compilarlo con un riferimento scritto reale.
- **I guard rail non vanno forzati** modificando manualmente il database per bypassarli. Se un guard rail blocca l'operazione, la situazione sottostante (ordine pendente, invito camera, ecc.) si risolve nel modo previsto per quel dominio, non aggirandola.
- **Le righe del registro GDPR non si cancellano** (`GdprErasureRequest`): è l'unico punto di recupero dell'identità originale, e va conservato per lo stesso periodo dei dati fiscali a cui fa riferimento (10 anni).
- **Eseguire l'operazione due volte "per sicurezza" non serve a nulla e va evitato**: è già bloccata dall'idempotenza, ma se mai bypassata manualmente creerebbe una seconda riga di registro con un'identità già anonimizzata, perdendo il riferimento originale.
- **Attenzione alle migrazioni del database**: qualsiasi modifica futura allo schema di queste tabelle va generata con `python upgrade-db.py --migrate` **solo su un database correttamente inizializzato**. Su un DB locale mai completamente migrato, questo comando può scatenare una funzione di auto-healing che collassa la cronologia delle migrazioni esistenti; in caso di dubbio sullo stato di un ambiente, verificare prima con `python upgrade-db.py` (senza `--migrate`) che l'output non menzioni "cronologia corrotta"/"backup".

---

## Garanzie verificate su anonimizzazione già eseguita

Il sistema garantisce che, quando un profilo viene anonimizzato:

1. **Lo snapshot pubblico dell'evento viene rigenerato correttamente.** Se l'utente anonimizzato compariva come membro di uno o più `EventStaffGroup` o aveva un `EventBadge` collegato a un evento, il file di snapshot pubblico (`static/snapshots/events/<anno>/<id_evento>/<lingua>.html`) mostra l'identità già anonimizzata (`deleted_user_<id>`) al posto del nome/username originale, in ogni punto in cui l'utente compariva - nessun residuo del nome reale resta nello snapshot pubblico dopo la rigenerazione.
2. **L'`id_member` di un utente anonimizzato non viene mai riassegnato a un altro socio.** Il numero di tessera di una persona anonimizzata resta nel database per design (vedi sopra). Il controllo di unicità applicato da `UserProfile.generate_identifiers()` interroga **tutte** le righe di `user_profiles` senza filtri su stato di anonimizzazione, quindi un `id_member` già usato - anche da un utente anonimizzato - risulta sempre occupato e non può essere assegnato a un nuovo socio. A livello di database non esiste un vincolo `UNIQUE` sulla colonna (scelta deliberata, perché il versionamento del profilo copia volutamente lo stesso `id_member` su più righe della stessa persona); l'unicità **tra persone diverse** è garantita esclusivamente a livello applicativo da questo controllo.
3. **Nessun `id_member` risulta condiviso tra utenti diversi.** Una verifica di aggregazione su `user_profiles` (`GROUP BY id_member HAVING COUNT(DISTINCT user_id) > 1`) deve restituire sempre zero righe: le uniche righe che condividono un `id_member` sono le diverse versioni storiche dello stesso utente (comportamento corretto, per via del versionamento), mai due persone diverse.

**Nota tecnica su edge-case storici**: le prime esecuzioni della funzionalità, precedenti all'introduzione del campo `original_id_member` sul registro e della rigenerazione automatica dello snapshot partecipanti, possono avere `GdprErasureRequest.original_id_member` a `NULL` - non era ancora previsto salvarlo - pur risultando comunque coerenti. In quei casi lo snapshot risultava già pulito per effetto della rilettura dei dati già anonimizzati al momento di una successiva (ri)generazione, non per intervento della funzione di rigenerazione automatica introdotta in seguito. Per ogni anonimizzazione eseguita dalle versioni correnti del sistema in avanti, entrambe le garanzie sono coperte direttamente dal codice, non per effetto collaterale.
