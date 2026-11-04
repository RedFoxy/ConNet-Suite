# Anonimizzazione GDPR (diritto all'oblio)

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

Quando un socio o utente chiede la cancellazione della propria utenza e dei propri dati personali (art. 17 GDPR, diritto all'oblio), il sistema **non può cancellare tutto**: documenti fiscali, movimenti di credito e rendicontazione RUNTS restano per obbligo di legge o legittimo interesse. Questa funzionalità anonimizza ciò che non serve conservare, lascia intatto ciò che la legge impone di conservare e tiene un registro separato, ad accesso ristretto, per ritrovare in futuro i record fiscali di una persona ormai anonima.

Serve a rispondere a una richiesta GDPR documentata. Non va usata come cancella-account generico, né per ripulire utenze inattive o doppioni.

---

## Quadro giuridico: cosa si può cancellare e cosa no

Il diritto alla cancellazione (art. 17 GDPR) non è assoluto, e nel nostro caso entra in conflitto con:

- **Obbligo di conservazione fiscale/contabile** (art. 17.3.b GDPR, art. 2220 c.c., normativa fatturazione elettronica): ordini pagati, ricevute, movimenti di credito vanno conservati **10 anni** dall'emissione.
- **Obbligo di rendicontazione al RUNTS** (D.Lgs. 117/2017, Codice del Terzo Settore): chi ha creato/chiuso una voce contabile deve restare tracciabile.
- **Legittimo interesse alla sicurezza** (art. 6.1.f GDPR): note disciplinari/di sicurezza su un utente (es. motivi di allontanamento da un evento) possono servire per la sicurezza futura di membri/staff, quindi non vengono cancellate insieme al resto.

Fare prima un backup completo "di riserva" dei dati, "nel caso servisse", **non è previsto e non è corretto**: duplicherebbe altrove i dati da cancellare, in violazione del principio di minimizzazione (art. 5.1.c). Le uniche conservazioni legittime sono quelle elencate sopra, già previste nel sistema.

---

## Come si usa - prassi corretta passo per passo

### Prerequisiti

- Sei loggato con un account che ha il permesso `admin.all` (solo ruolo `Admin`).
- Hai un riferimento scritto della richiesta (email, ticket, messaggio): serve per compilare "canale/riferimento" e, idealmente, come allegato.
- Hai verificato che la persona non abbia situazioni pendenti (vedi [Guard rail](#guard-rail---quando-loperazione-viene-rifiutata)); se ne ha, vanno risolte PRIMA di procedere.

### Passi

1. Vai su `/admin/users/<id_utente>/actions` (scheda **Azioni** del dettaglio utente, dalla v1.82.0).
2. Nella card "Azioni sul Socio" il pulsante rosso "Anonimizza account (GDPR)" è nella colonna di destra (visibile solo con `admin.all`); la motivazione scritta a sinistra precompila "Motivo/note" della conferma.
3. Clicca "Anonimizza account (GDPR)": si apre un modal di conferma. Se l'operazione viene rifiutata (username errato, canale mancante, guard rail) si torna alla scheda Azioni.
4. Compila:
   - **Canale/riferimento della richiesta** (es. "Email del 10/08/2026")
   - **Motivo/note** (es. "Richiesta esplicita di cancellazione dati via email")
   - **Username di conferma**: va digitato l'username esatto dell'utente, e il bottone resta disabilitato finché non corrisponde. Evita click accidentali su un'operazione irreversibile.
5. Clicca "Anonimizza definitivamente".
6. Vieni reindirizzato alla pagina di dettaglio del record appena creato. Da qui puoi allegare subito la richiesta scritta dell'utente e, quando disponibile, la delibera/conferma del Consiglio Direttivo (vedi [Allegati](#allegati-alla-richiesta-prova-scritta-delibera-cda)).
7. Rispondi alla persona confermando l'anonimizzazione e indicando quali categorie di dati restano conservate per obbligo di legge e per quanto tempo (10 anni per i dati fiscali).

### Se l'operazione viene rifiutata

Il flash elenca cosa va risolto (es. "L'utente ha 1 ordine/i non finalizzato/i"). Risolvi quella situazione, per esempio annullando o completando l'ordine pendente, e riprova. I guard rail non si possono forzare né aggirare, per scelta: con situazioni pendenti aperte lo stato del sistema resterebbe incoerente (per esempio un ordine "in corso" il cui titolare non esiste più).

---

## Cosa succede ai dati, nel dettaglio

Tutto avviene in un'unica transazione: o va tutto a buon fine, o non cambia nulla (rollback completo, incluso l'archivio già scritto su disco).

Il sistema non trasferisce mai dati a terzi o fuori dal proprio database. Le operazioni sono quattro: **cancella** definitivamente ciò che non serve conservare (file fisici, righe non fiscali), **anonimizza sul posto** ciò che deve restare come riga per integrità referenziale ma senza contenuto personale, **lascia intatto** ciò che la legge impone di conservare, e **crea** l'archivio ZIP e la riga di registro.

### Viene ANONIMIZZATO sul posto (la riga resta, il contenuto personale no)

- **`User`**: username → `deleted_user_<id>`, email → `deleted_user_<id>@connet.local`, password invalidata, `is_verified=False`, sessioni invalidate, ruoli rimossi, `telegram_chat_id`/dati di rimborso (`refund_iban`, `refund_iban_holder`, `refund_paypal_email`) azzerati, motivazione della disattivazione account (`account_disabled_reason`, testo libero dello staff) azzerata; stato e data della disattivazione restano. `UserProfile.admin_rejection_reason` non viene azzerato: contiene la motivazione di dimissione/espulsione letta dal Libro soci, registro con valore legale.
- **Tutte le versioni storiche di `UserProfile`**, non solo quella attiva (lo storico esiste per il versionamento delle domande di ammissione): nome, cognome, data di nascita, codice fiscale, indirizzo, telefono, allergie, dati pubblici del profilo (bio, foto), `card_token` (il "PIN" della tessera) vengono azzerati o sostituiti con placeholder. `id_member` (il numero di tessera, pubblico e già stampato su badge fisici) **resta invariato di proposito**: serve a riconciliare gli scan storici dei badge ed è un identificativo pubblico, non un segreto.

  **Unicità anche rispetto a utenti già anonimizzati**: `id_member` NON ha un vincolo `UNIQUE` a livello di database. L'opzione è stata valutata e scartata, perché `UserProfile.clone_for_update()` copia di proposito lo stesso `id_member` su ogni nuova versione di profilo della stessa persona (versionamento), quindi più righe con lo stesso `id_member` per lo stesso utente sono normali. L'unicità **tra utenti diversi** è garantita a livello applicativo da `UserProfile.generate_identifiers()`: prima di assegnare un nuovo numero controlla `UserProfile.query.filter_by(id_member=candidate).first()` su **tutte** le righe della tabella `user_profiles`, senza alcun filtro su `is_latest` né su uno stato "anonimizzato" (che non esiste come colonna). Il numero di tessera di una persona anonimizzata resta nella tabella (per design, vedi sopra) e questo controllo lo trova come quello di un socio attivo, quindi **non viene mai riassegnato a qualcun altro**, che il titolare originale sia stato anonimizzato o no. La garanzia è stata verificata direttamente sul database, vedi [Garanzie verificate su anonimizzazione già eseguita](#garanzie-verificate-su-anonimizzazione-già-eseguita).
- **`EventBadge`**: campi testuali del badge (fursona, nome reale, ecc.) azzerati; i file fisici collegati vengono invece cancellati, vedi sotto.
- **`EventRoom.owner_note`** (v1.83.0): la nota privata delle camere di cui l'utente è proprietario (testo libero pensato per telefono, dati per la quota, codici) viene azzerata. Il resto della camera resta (storico dei soggiorni).
- **`SystemLog`/`BadgeScanLog`**: l'indirizzo IP collegato all'utente viene troncato. Dove l'utente compariva come "target" di un'azione staff, l'etichetta diventa l'identità già anonimizzata, mai lo username originale, per non reintrodurlo in un log a visibilità più ampia (vedi [Permessi](#permessi-e-audit-trail)). Nei `details` JSON viene azzerato anche il testo libero scritto dallo staff su di lui: `motivazione` di `user.disable`/`user.enable` e `checkin_notes` di `event.checkin.revoke` (voci con `details.user_id` dell'utente); le voci restano.

### Viene CANCELLATO definitivamente (dato facoltativo, nessun obbligo di conservazione)

- **`UserSocial`, `Notification`**: righe cancellate.
- **File fisici del badge** (foto caricata, immagine renderizzata) e **file pubblici residui su `/static`** (ricevute PDF in cache, biglietti PDF, QR code dell'evento): cancellati dal disco. Sono cache rigenerabili, non il documento fiscale legale.

### Viene RIGENERATO (ricostruito ex novo senza il dato personale)

- **Pagina partecipanti (06/10/2026)**: un utente anonimizzato (`User.is_gdpr_anonymized`) è trattato come chi non ha profilo pubblico né fursuit. Finisce tra i partecipanti "misteriosi", non compare tra le fursuit e nello staff ha una card senza nome e senza link. `deleted_user_<id>` non compare mai nelle pagine pubbliche.
- **Snapshot pubblico dei partecipanti a un evento**: se l'utente compariva con nome pubblico/username in uno snapshot HTML già generato per un evento a cui ha partecipato (come biglietto+ruolo pubblico, fursuiter o membro di uno staff group), il file viene rigenerato dai dati già anonimizzati e il nome sparisce. Se l'utente non compariva mai con un nome (es. semplice acquirente di biglietto, sempre mostrato in forma anonima), il file non viene toccato.
- **Copie delle foto negli snapshot partecipanti**: avatar, fursuit e foto badge della persona copiati nelle cartelle `img/` degli snapshot si cancellano sempre (`remove_user_snapshot_images`), anche se la rigenerazione di un evento fallisce.

### NON viene MAI toccato (obbligo di legge / legittimo interesse)

- **`Order`** (ordini): stato, importo e metodo di pagamento restano intatti, perché è un record contabile. Vengono azzerati solo i 3 campi bancari collegati al rimborso (`refund_iban`, `refund_iban_holder`, `refund_paypal_email`), che sono un dato personale bancario e non un dato fiscale immutabile.
- **`Receipt`** (ricevute fiscali): mai modificate. Contengono lo snapshot congelato dei dati dell'acquirente al momento del pagamento, cioè il documento che la legge impone di conservare per 10 anni.
- **`CreditLedgerEntry`** (movimenti di credito residuo): registro append-only, mai modificato per nessun motivo.
- **`RuntsExpense`, `RuntsIncomeOverride`, `RuntsFiscalYear`**: dati di rendicontazione RUNTS.
- **`UserNote`**: note disciplinari/di sicurezza, conservate per decisione esplicita a tutela della sicurezza di membri/staff futuri (legittimo interesse).
- **Tabelle `assembly_*`** (`Assembly`, `AssemblyAttendee`, `AssemblyDelegation`, `AssemblyVote`, `AssemblyMinutes`, `AssemblyConvocationLog`, ecc.): mai toccate dall'anonimizzazione GDPR. Un riferimento a un utente anonimizzato in un verbale, in una presenza/delega o in un log di convocazione resta una FK verso l'utente anonimizzato, che a sua volta espone i dati standard post-anonimizzazione (es. nome "Utente Anonimizzato #N"). Questo rispetta la conservazione legale dei documenti societari: il verbale di un'assemblea è un atto sociale, non un dato personale disponibile. La decisione è presa per analogia con `Order`/`Receipt` sopra, ma non è mai stata validata esplicitamente per questo modulo. Se in futuro servisse anonimizzare in modo selettivo il testo libero di un verbale (es. `AssemblyMinutes.discussion_notes` può citare per nome un socio non più anonimo nel testo), va trattata come decisione a sé, non dedotta da questa nota.
- **`InfopointLivePhoto`** (foto Live mandate dal bot agli infopoint, v1.128.0): prova dell'invio, non si cancellano. Nella stessa transazione tutte le foto dell'utente (anche quelle già rifiutate) ricevono `gdpr_hidden_at`, senza toccare stato e campi di moderazione (prova di chi ha deciso e quando); dopo il commit la copia pubblica lascia `static/`, le TV si aggiornano e i messaggi di moderazione su Telegram diventano "🔒 Foto rimossa (richiesta privacy)" senza tasti né dati personali. Righe e originali (storage privato) restano, con `display_name`, didascalia e chat Telegram; le righe con `gdpr_hidden_at` sono escluse dalle TV, dalla galleria admin (filtri e conteggi), dalle sue rotte (404) e dalla moderazione da Telegram. Dettagli in `README-INFOPOINT.md`, "Foto Live › GDPR".

### Cosa viene generato

- Un **archivio ZIP** con tutto ciò che resta legalmente conservato relativo a quella persona (ricevute PDF, export ordini in JSON, log di sicurezza, foto Live: `live_photos.json` con i dati dell'invio e gli originali in `live_photos/`), salvato in una cartella privata del server (mai sotto `/static`, mai raggiungibile pubblicamente). Il percorso è risolto da `storage_path('private_gdpr_archives', ...)` (`app/utils/storage.py`): in produzione e in sviluppo normale resta sotto la root dell'app, mentre sotto la suite di test risolve sotto `STORAGE_ROOT`, una cartella isolata. Così un test che crea ed elimina un archivio GDPR non tocca mai file reali, anche se l'ID utente/richiesta coincide per caso con uno reale.
- Una riga nel **registro GDPR** (`GdprErasureRequest`) con username/email/member ID *originali* (prima dell'anonimizzazione). È l'unico posto in cui queste informazioni sopravvivono, visibile solo a chi ha `admin.all`.

---

## Guard rail - quando l'operazione viene rifiutata

L'anonimizzazione viene **rifiutata** (nessuna modifica al DB) se, al momento della richiesta, l'utente:

- ha ordini in stato non finalizzato (`pending_payment`, `pending_approval`, `pending_membership`, `pending_cancellation`);
- ha un blocco rimborso (`RefundLock`) attivo;
- ha una domanda di ammissione/modifica profilo in valutazione (stato `pending`);
- ha un invito camera pendente, o è owner di una stanza con altri occupanti attivi;
- ha una richiesta di trasferimento/cancellazione/cambio data/cambio tipo camera in corso;
- è già stato anonimizzato in precedenza (idempotenza: l'operazione non si ripete sullo stesso utente);
- è l'account di chi sta eseguendo l'operazione (un admin non può anonimizzare se stesso).

Ognuna di queste condizioni va risolta a mano prima di riprovare: non esiste un flag per aggirarle.

---

## Allegati alla richiesta (prova scritta, delibera CDA)

Dalla pagina di dettaglio del record (raggiungibile subito dopo l'esecuzione, o in seguito dal registro) puoi allegare documenti a supporto della richiesta:

- **Formati ammessi**: PDF e immagini (`pdf`, `jpg`, `jpeg`, `png`).
- **Dimensione massima**: 10 MB per file (limite globale dell'applicazione).
- Si possono allegare la richiesta scritta originale dell'utente (email esportata, screenshot) e, quando disponibile, la delibera/conferma del Consiglio Direttivo che autorizza l'operazione.
- Ogni upload, download o cancellazione di un allegato è tracciato nel registro di audit (`SystemLog`), perché questi file contengono dati personali della persona anonimizzata.
- Gli allegati si possono cancellare (per correggere upload errati) e non c'è un limite al numero di file per record.

Non serve allegare tutto subito: puoi tornare sulla pagina di dettaglio in qualsiasi momento (es. quando arriva la delibera del CDA) per completare la documentazione.

---

## Il registro GDPR - come ritrovare una persona anonimizzata

Il menu admin (stesso punto del "Registro Attività") ha la voce "Registro anonimizzazioni GDPR", raggiungibile anche da `/admin/gdpr-erasure-requests`.

- Si può **cercare per username, email o numero di tessera (member ID) originali** della persona. Sono gli unici identificativi che sopravvivono all'anonimizzazione, visibili solo a chi ha `admin.all`.
- Da ogni riga si apre il dettaglio (dati della richiesta, allegati) e si scarica l'archivio ZIP con tutto ciò che resta legalmente conservato, per rispondere in futuro a una richiesta della persona stessa o dell'Agenzia delle Entrate.

Il registro è **permanente**: non esiste, e non deve esistere, un modo per cancellarne una riga, altrimenti si perderebbe la tracciabilità che la funzionalità deve garantire.

---

## Cosa NON fa

- Non cancella fisicamente l'account: `User`/`UserProfile` restano come righe nel DB, con i dati anagrafici svuotati. Invece di una `DELETE` fa una sovrascrittura mirata, perché una cancellazione fisica romperebbe l'integrità referenziale di `Order`, `EventBadge`, `CreditLedgerEntry` e delle altre tabelle che referenziano l'utente con FK `NOT NULL`.
- Le candidature libere (Dealer's Den, Panel, Volontari) restano fuori dall'operazione, perché nel database non hanno un collegamento diretto (FK) all'utente. Se la persona ha inviato una di queste candidature con i propri dati, va gestita a parte, a mano.
- La portabilità dei dati (art. 20 GDPR) non è una funzione self-service per l'utente finale: l'archivio generato è per uso interno dello staff, non un pannello "scarica i tuoi dati".
- Non invia comunicazioni automatiche alla persona: la risposta alla richiesta la dà lo staff a mano, sullo stesso canale da cui è arrivata.
- Non è un backup: non genera né mantiene copie "di riserva" oltre a quanto già imposto dagli obblighi di legge (vedi sopra).

---

## Permessi e audit trail

- Tutte le route (esecuzione, registro, dettaglio, allegati) richiedono il permesso **`admin.all`**, senza alternative né permessi granulari più deboli.
- Ogni esecuzione invia un DM Telegram solo agli utenti con `admin.all` (non al gruppo Staff generico), così l'operazione è visibile subito senza estenderla a tutto lo staff.
- Ogni accesso ai dati residui (download archivio, upload/download/cancellazione allegati) viene registrato in `SystemLog`, ma **mai con username/email originali** nell'etichetta: `SystemLog` è leggibile con il permesso `system.audit`, più ampio di `admin.all`, quindi l'identità pre-anonimizzazione resta visibile solo nel registro GDPR dedicato.

---

## Modelli del database coinvolti

| Modello | Ruolo |
|---|---|
| `User`, `UserProfile` | Account e dati anagrafici - anonimizzati |
| `EventBadge` | Badge evento - campi testuali anonimizzati, file fisici cancellati |
| `EventRoom` | Camere di cui l'utente è proprietario - solo `owner_note` azzerata |
| `UserSocial`, `Notification` | Cancellati |
| `SystemLog`, `BadgeScanLog` | Audit trail - IP troncato, etichette anonimizzate dove l'utente è target |
| `Order`, `Receipt`, `CreditLedgerEntry` | Record fiscali/contabili - **mai toccati** (salvo i 3 campi bancari su `Order`) |
| `RuntsExpense`, `RuntsIncomeOverride`, `RuntsFiscalYear` | Rendicontazione RUNTS - **mai toccati** |
| `UserNote` | Note disciplinari/sicurezza - **mai toccate** |
| `GdprErasureRequest` | Registro permanente: identità originali (username/email/member ID), motivo, chi ha eseguito, path dell'archivio, `pending_physical_cleanup` (file/cartelle ancora da cancellare fisicamente, vedi sotto) |
| `GdprErasureAttachment` | Allegati al record (richiesta scritta, delibera CDA) |

Codice: `app/services_gdpr.py` (logica: guard rail, anonimizzazione, archivio, rigenerazione snapshot, `retry_pending_gdpr_cleanup()`), `app/blueprints/admin/users.py` (route), `app/telegram_service.py` (`notify_admins_telegram_alert`), `app/email_service.py` (`send_gdpr_cleanup_failed_alert`), `app/models/user.py` (`GdprErasureRequest`, `GdprErasureAttachment`), `app/cron.py` (Task 9), `app/utils/storage.py` (`storage_path()`, isolamento archivio/allegati in ambiente di test).

---

## Resilienza a crash/interruzioni durante l'anonimizzazione

`gdpr_anonymize_user()` segue il pattern "commit-then-delete": l'anonimizzazione DB (username, email, campi profilo, ecc.) va in un unico commit atomico, e solo dopo che quel commit è riuscito si tenta la cancellazione fisica dei file (avatar, cache ricevute/biglietti, QR code). Così un rollback non può lasciare una colonna che punta a un file già sparito, né un file cancellato senza traccia nel DB.

Cosa succede se il processo si interrompe (crash, kill, mancanza di corrente) in ciascun punto:

- **Prima del commit DB**: l'eccezione viene intercettata, la transazione fa rollback e l'unico artefatto fuori transazione (l'archivio ZIP appena scritto) viene rimosso. Nessun dato perso, nessun residuo.
- **Dopo il commit DB, prima o durante la cancellazione fisica**: entra in gioco `pending_physical_cleanup`, un elenco JSON dei file/cartelle ancora da cancellare scritto **nella stessa transazione** del commit principale. Un commit separato non andrebbe bene: un crash tra i due lascerebbe il residuo non tracciato. Se il processo si interrompe qui, il DB resta anonimizzato correttamente e questa colonna è l'unica traccia di cosa manca. Serve perché, una volta anonimizzato il profilo, i nomi file originali (es. `profile.public_avatar`) non si possono più ricostruire dal DB.
- **Il Task 9 del cron** (`app/cron.py`, esegue `retry_pending_gdpr_cleanup()`) ritenta la cancellazione per ogni riga con `pending_physical_cleanup` ancora valorizzato e azzera la colonna quando riesce. Se il fallimento persiste anche dopo il retry (in questo caso non è un crash ma un problema di fondo: permessi, disco pieno, filesystem in sola lettura), avvisa via email (`MAIL_LOGS`, con fallback automatico a `MAIL_SALES` se `MAIL_LOGS` non è configurata) e via Telegram (canale aggregato di fine cron, lo stesso degli altri task).

In nessuno scenario di interruzione si perdono in modo irrecuperabile dati del DB o file: il caso peggiore è un residuo fisico, rilevato e segnalato in automatico.

---

## Errori operativi da evitare

- **Il campo "canale/riferimento" non è opzionale.** Registra quando e come è arrivata la richiesta: non eseguire l'operazione senza compilarlo con un riferimento scritto reale.
- **Non forzare i guard rail** modificando a mano il database. Se un guard rail blocca l'operazione, la situazione sottostante (ordine pendente, invito camera, ecc.) si risolve con il percorso previsto per quel dominio.
- **Le righe del registro GDPR non si cancellano** (`GdprErasureRequest`): sono l'unico punto di recupero dell'identità originale e vanno conservate per lo stesso periodo dei dati fiscali a cui fanno riferimento (10 anni).
- **Non eseguire l'operazione due volte "per sicurezza"**: l'idempotenza la blocca già, ma se venisse aggirata a mano creerebbe una seconda riga di registro con un'identità già anonimizzata, perdendo il riferimento originale.
- **Attenzione alle migrazioni del database**: ogni modifica futura allo schema di queste tabelle va generata con `python upgrade-db.py --migrate` **solo su un database correttamente inizializzato**. Su un DB locale mai migrato del tutto, il comando può avviare una funzione di auto-healing che collassa la cronologia delle migrazioni esistenti. In caso di dubbio sullo stato di un ambiente, verificare prima con `python upgrade-db.py` (senza `--migrate`) che l'output non menzioni "cronologia corrotta"/"backup".

---

## Garanzie verificate su anonimizzazione già eseguita

Quando un profilo viene anonimizzato:

1. **Lo snapshot pubblico dell'evento viene rigenerato correttamente.** Se l'utente anonimizzato era membro di uno o più `EventStaffGroup` o aveva un `EventBadge` collegato a un evento, il file di snapshot pubblico (`static/snapshots/events/<anno>/<id_evento>/<lingua>.html`) mostra l'identità già anonimizzata (`deleted_user_<id>`) al posto del nome/username originale in ogni punto in cui l'utente compariva. Dopo la rigenerazione nello snapshot pubblico non resta traccia del nome reale.
2. **L'`id_member` di un utente anonimizzato non viene mai riassegnato a un altro socio.** Il numero di tessera di una persona anonimizzata resta nel database per design (vedi sopra). Il controllo di unicità di `UserProfile.generate_identifiers()` interroga **tutte** le righe di `user_profiles` senza filtri sullo stato di anonimizzazione, quindi un `id_member` già usato, anche da un utente anonimizzato, risulta sempre occupato e non può andare a un nuovo socio. Nel database non c'è un vincolo `UNIQUE` sulla colonna (scelta voluta, perché il versionamento del profilo copia lo stesso `id_member` su più righe della stessa persona); l'unicità **tra persone diverse** è garantita solo a livello applicativo da questo controllo.
3. **Nessun `id_member` è condiviso tra utenti diversi.** Una verifica di aggregazione su `user_profiles` (`GROUP BY id_member HAVING COUNT(DISTINCT user_id) > 1`) deve restituire sempre zero righe: le sole righe che condividono un `id_member` sono le versioni storiche dello stesso utente (comportamento corretto, per via del versionamento), mai due persone diverse.

**Nota tecnica sui casi storici**: le prime esecuzioni della funzionalità, precedenti al campo `original_id_member` sul registro e alla rigenerazione automatica dello snapshot partecipanti, possono avere `GdprErasureRequest.original_id_member` a `NULL` (allora non veniva salvato) pur restando coerenti. In quei casi lo snapshot era già pulito perché una (ri)generazione successiva aveva riletto i dati già anonimizzati, senza intervento della funzione di rigenerazione automatica introdotta dopo. Per ogni anonimizzazione eseguita dalle versioni correnti in avanti, entrambe le garanzie sono coperte direttamente dal codice.
