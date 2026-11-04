# Integrazione Telegram - ConNet Suite

*[Read in English](README-TELEGRAM_EN.md)*

Attivazione dell'integrazione Telegram: creazione del bot, credenziali, configurazione del webhook e funzioni di invio messaggi.

---

## 1. Creare il bot su Telegram

1. Apri Telegram e cerca **@BotFather**.
2. Invia il comando `/newbot`.
3. Segui le istruzioni: scegli un **nome** (es. `ConNet Bot`) e uno **username** (deve finire in `bot`, es. `connet_bot`).
4. BotFather risponde con il **token** del bot, nel formato:

   ```
   123456789:*****************************
   ```

   Copia il token, serve nei passi successivi.

5. (Facoltativo ma consigliato) Imposta avatar e descrizione del bot:
   - `/setuserpic` - carica un'immagine profilo
   - `/setdescription` - testo mostrato agli utenti prima di avviare il bot
   - `/setcommands` - registra i comandi visibili nella tastiera del bot (vedi sezione 6)

---

## 2. Ottenere l'ID del gruppo Staff

Il portale invia allerte automatiche (errori 500, broadcast completati, ecc.) a un gruppo Telegram riservato allo staff.

1. Crea un gruppo Telegram (o usa uno esistente) e aggiungi il bot come **amministratore**.
2. Invia un messaggio qualsiasi nel gruppo.
3. Apri nel browser:

   ```
   https://api.telegram.org/bot<TOKEN>/getUpdates
   ```

   Sostituisci `<TOKEN>` con il token ottenuto al passo 1.

4. Nella risposta JSON, cerca il campo `"chat"` con `"type": "group"` o `"supergroup"`. L'ID è il valore di `"id"`, tipicamente un numero negativo come `-1001234567890`.

> **Nota:** se `getUpdates` restituisce un array vuoto, assicurati di aver inviato almeno un messaggio nel gruppo dopo aver aggiunto il bot.

---

## 3. Configurare il webhook

Il webhook permette a Telegram di inviare al portale i messaggi che gli utenti scrivono al bot (comandi `/profilo`, `/biglietto`, ecc.).

### 3.1 - URL del webhook

Il portale espone l'endpoint:

```
https://<tuo-dominio>/telegram/webhook/<TELEGRAM_WEBHOOK_SECRET>
```

Il `TELEGRAM_WEBHOOK_SECRET` viene generato automaticamente da `init-setup.py` alla prima esecuzione. Puoi recuperarlo dal pannello Admin → Impostazioni → `TELEGRAM_WEBHOOK_SECRET`.

Il webhook (`telegram_webhook`) è esente da CSRF (`@csrf.exempt` direttamente sulla view): Telegram fa POST senza token. Se il bot non risponde a nessun comando e i log mostrano `POST /telegram/webhook/... 400`, l'esenzione non è più sulla view (regressione 1.69.3, corretta in 1.69.5).

### 3.2 - Registrare il webhook su Telegram

Chiama l'API di Telegram dal browser o con `curl`:

```bash
curl "https://api.telegram.org/bot<TOKEN>/setWebhook" \
  --data "url=https://<tuo-dominio>/telegram/webhook/<SECRET>" \
  --data "allowed_updates=[\"message\",\"callback_query\",\"inline_query\"]" \
  --data "drop_pending_updates=true"
```

Senza `callback_query` in `allowed_updates` Telegram non consegna i tocchi sui tasti inline (il tasto lampeggia e non succede nulla); senza `inline_query` non funziona l'invito in camera dall'elenco delle chat (vedi "Revisione lotto 4"). Il tasto **Registra webhook** in Comunicazioni › Telegram registra l'URL del sito in uso (`BASE_URL`) con tutti i tipi (`register_telegram_webhook()` in `app/telegram_service.py`): dopo un cambio di dominio va ripremuto, Telegram tiene il vecchio indirizzo e non segue i redirect.

**Stato del webhook** (Comunicazioni › Telegram, con `admin.settings`): a ogni apertura la pagina legge `getWebhookInfo` e mostra il dominio registrato (in rosso se diverso da `BASE_URL`), i tipi di update ricevuti (in rosso se manca `callback_query` o `inline_query`), la modalità inline letta da `getMe` (`supports_inline_queries`; in rosso se spenta, si accende su BotFather con `/setinline`; la riga non compare se `getMe` non risponde), i messaggi in coda e l'ultimo errore. Telegram non mostra il contenuto della coda finché il webhook è attivo, solo il numero. Registra webhook usa sempre il `BASE_URL` del sito in uso; la casella "Scarta i messaggi in coda" passa `drop_pending_updates` invece di farli consegnare.

Risposta attesa:

```json
{"ok": true, "result": true, "description": "Webhook was set"}
```

### 3.3 - Verificare lo stato del webhook

```bash
curl "https://api.telegram.org/bot<TOKEN>/getWebhookInfo"
```

Campi rilevanti nella risposta:
- `url` - deve corrispondere all'URL impostato
- `has_custom_certificate` - `false` se usi un certificato standard (Let's Encrypt)
- `last_error_message` - se presente, indica un problema (es. dominio non raggiungibile)
- `pending_update_count` - quanti aggiornamenti sono in coda (deve essere 0 a regime)

### 3.4 - Rimuovere il webhook (solo se necessario)

```bash
curl "https://api.telegram.org/bot<TOKEN>/deleteWebhook"
```

---

## 4. Configurare le impostazioni nel pannello Admin

Vai su **Admin → Impostazioni di Sistema** e compila i seguenti valori:

| Chiave                     | Valore                                                         |
|----------------------------|----------------------------------------------------------------|
| `TELEGRAM_BOT_TOKEN`       | Token ottenuto da BotFather (es. `123456:*********`)           |
| `TELEGRAM_BOT_USERNAME`    | Username del bot **senza `@`** (es. `connet_bot`)              |
| `TELEGRAM_STAFF_GROUP_ID`  | ID del gruppo staff (es. `-1001234567890`)                     |
| `TELEGRAM_WEBHOOK_SECRET`  | Generato automaticamente - non modificare senza aggiornare il webhook |

---

## 5. Come funziona il collegamento account utente

1. L'utente clicca **"Collega Telegram"** nelle preferenze del portale (o dal banner in homepage).
2. Il portale genera un token monouso (32 caratteri, TTL 10 minuti) salvato in Redis con chiave `tg_link_<token>`.
3. L'utente vede la pagina `telegram/connect.html` con il pulsante "Apri Telegram" (`https://t.me/<bot_username>?start=<token>`) e, come riserva, il comando `/start <token>` da copiare e inviare a mano al bot: con la chat già aperta alcuni client (Telegram Desktop/Web) aprono la chat senza inviare il codice (v1.84.0).
4. Il bot riceve il comando `/start <token>` via webhook.
5. Il portale verifica il token in Redis, salva il `chat_id` Telegram sull'utente e cancella il token.
6. Sicurezze attive:
   - Un `chat_id` Telegram può essere collegato a un solo account ConNet.
   - Il token scade dopo 10 minuti.
   - Il rate-limiter blocca più di 3 richieste/minuto per utente.

### Collegamento partito dal bot (v1.91.0)

Chi scrive al bot senza essere collegato (anche con un `/start <token>` scaduto) riceve il tasto **🔗 Collega il mio account**, che apre `<BASE_URL>/telegram/link/<gettone>`:

1. Il gettone (`tg_rlink_<gettone>` in Redis, 10 minuti, monouso) porta `chat_id`, nome e @username della chat; ai messaggi successivi della stessa chat il bot ripropone lo stesso gettone finché vale (`tg_rlink_chat_<chat_id>`). Solo chat private, mai i gruppi.
2. La pagina richiede l'accesso (`login_required`, poi torna lì) e mostra **quale account Telegram** si sta collegando, con nome e @username, e chiede conferma con un POST (CSRF). Il GET non collega nulla.
3. Alla conferma il gettone si consuma, il `chat_id` va sul profilo, il bot manda il benvenuto con il menu a tasti, parte un avviso di sicurezza via email (sempre, come per la 2FA) e un record `telegram.link_from_bot` nel Registro Attività. Se il profilo aveva un altro Telegram, quello riceve l'avviso di scollegamento.
4. Rifiuti: gettone scaduto o già usato (410), chat già collegata a un altro profilo (409, va scollegata prima da lì).

**Lingua** (v1.92.2): il gettone porta anche la lingua dell'app Telegram (italiano, oppure inglese per tutte le altre, stessa regola delle risposte del bot). Un visitatore non ancora entrato che apre il link vede il login in quella lingua (la route imposta `session['language']` prima del redirect, al posto di `@login_required`); la pagina di conferma si mostra nella lingua di Telegram anche se il profilo ne ha un'altra.

La conferma esplicita serve contro chi manda il proprio link a un altro utente: senza, aprendolo, il Telegram di chi l'ha generato finirebbe collegato al profilo della vittima. Route `telegram.link_from_bot`, template `telegram/link_from_bot.html`, test in `test/test_telegram_link_from_bot.py`.

### Registrazione dal bot (v1.92.0)

Il messaggio per chi non è collegato ha due tasti: **🔗 Ho già un account: collegalo** (collegamento dal sito, sopra) e **🆕 Non ho un account: crealo**. Il secondo avvia la registrazione in chat (`app/services/bot_signup.py`, callback `rg:`):

1. **Username**: il bot propone quello di Telegram con un tasto (solo se valido e libero) oppure si scrive; stesse regole del sito (`is_valid_username`), confronto senza distinzione di maiuscole.
2. **Email**: si scrive; se ha già un account il bot lo dice e propone il collegamento dal sito.
3. **Riepilogo** con Crea account / Ricomincia / Annulla.
4. Alla conferma l'account nasce **già collegato** alla chat: profilo in bozza, lingua del client Telegram (it/en), **nessuna password**, email non verificata. Parte l'email "Verifica email e imposta password" (`send_bot_created_user_email`, template `email/bot_user_created.html`), che usa lo stesso link degli account creati dall'admin (`auth.activate_new_account`, 24 ore, poi accesso automatico). La password non passa mai dalla chat. Il resto del profilo (dati anagrafici, consensi) si completa sul sito come dopo ogni registrazione.

Il benvenuto contiene il menu a tasti, **📧 Rimanda l'email di attivazione** (al massimo 3 volte l'ora) e **✏️ Correggi email** (v1.92.1): finché l'account non è attivato (email non verificata e nessuna password) si scrive l'email giusta in chat, l'account si aggiorna, il link mandato al vecchio indirizzo smette di valere (nuovo `security_stamp`) e parte quello nuovo; record `telegram.signup_email_fix` nel Registro Attività, al massimo 3 correzioni l'ora. Ad account attivo l'email si cambia solo dal sito. Limiti: stato della procedura 15 minuti (`tg_reg_<chat_id>`), al massimo 2 account creati dalla stessa chat in 24 ore, solo chat private, nessuna registrazione con il sistema chiuso (`is_system_locked`). Test in `test/test_bot_signup.py`.

Per **scollegare** il bot: Admin → profilo utente → scollega, oppure direttamente l'utente dalle preferenze. Il portale cancella prima il collegamento nel DB, poi manda la conferma di scollegamento al chat_id salvato in precedenza.

---

### Collegamento guidato dallo staff (v1.113.0)

Scheda **Telegram** nel dettaglio utente admin (`admin.user_detail_telegram`, permesso `user.manage`):

- stato: collegato sì/no, username dichiarato nella scheda associativa, notifiche Telegram attive/disattivate, bot, data dell'ultimo ripristino del popup;
- **Invia invito via email** (stessa email `email/telegram_invite.html` della scheda Comunicazioni, helper `_send_telegram_invite`);
- **Genera link di collegamento**: gettone `tg_link_<token>` → id utente (lo stesso del collegamento dal sito, monouso: il bot lo cancella al primo `/start`), valido 24 ore (`TELEGRAM_STAFF_LINK_TTL`); il link attivo dell'utente è in `tg_staff_link_<user_id>`. La pagina mostra link diretto `https://t.me/<bot>?start=<token>`, QR code, comando `/start <token>` e un messaggio pronto da copiare nella lingua dell'utente. Rigenerare annulla il link precedente; "Annulla link" lo invalida;
- **Mostra di nuovo il popup Telegram**: imposta `User.telegram_popup_reset_at`; `base.html` la passa nel JSON `wo-base-data` (`onboarding.telegramResetStamp`) e `static/js/base/onboarding.js` la confronta con `localStorage.wildout_tg_reset_seen` e, se diversa, cancella il "non mostrare più" (`wildout_hide_tg_forever`) e la posticipazione di sessione. Stesso meccanismo per il popup del profilo pubblico (`User.profile_popup_reset_at`, pulsante in fondo alla scheda **Vetrina**, chiavi `wildout_prf_*`).

Azioni registrate nel log attività (`user.telegram.link_generated`, `link_revoked`, `invite_sent`, `popup_reset`, `user.public.popup_reset`).

## 6. Comandi disponibili nel bot

Registrali su BotFather con `/setcommands` per mostrarli nella tastiera:

```
profilo - Stato associazione e quota sociale
ordini - Riepilogo ultimi acquisti
biglietto - QR Code del pass di ingresso
stanza - Sottomenu prenotazione hotel (dettagli e gestione)
location - Indirizzo e link Google Maps dell'evento
lingua_it - Imposta la lingua del bot in Italiano
language_en - Set bot language to English
help - Mostra tutti i comandi disponibili
```

Il bot supporta entrambe le lingue (`it`/`en`). La lingua viene salvata nel profilo utente ed è sincronizzata con le preferenze del portale.

`ordini` e `biglietto` mostrano solo ordini pagati per eventi **futuri o in corso** (`Event.end_date >= now`, stesso filtro su entrambi da 22/09/2026). Un ordine pagato per un evento già concluso non compare in nessuno dei due comandi, anche se non è stato annullato.

### Tasti inline in tutto il bot (v1.89.0)

Ogni menu e ogni elenco del bot ha **tasti inline** al posto dei comandi da toccare nel testo. I comandi scritti a mano (`/profilo`, `/invita 12345678`, `/staff_camere_trasferimento_80 rifiuta`, …) funzionano ancora.

- Menu: il testo elenca icona, nome e descrizione delle voci, i tasti le aprono. Toccare una cartella, Indietro o Home **riscrive lo stesso messaggio**; un'azione risponde con un messaggio nuovo. I tasti portano il comando assoluto della voce (es. `/stanza_gestione_espelli`), quindi funzionano anche dopo che la posizione nel menu (10 minuti in Redis) è scaduta.
- Elenchi: inviti, richieste e trasferimenti ricevuti (Accetta / Rifiuta), utenti da invitare, camere libere, ospiti da espellere, destinatari del trasferimento, date di arrivo/partenza (due messaggi), tipi camera disponibili, richieste da ritirare, lingua (🇮🇹 / 🇬🇧).
- Conferma: le azioni delicate chiedono prima conferma con un messaggio Conferma / Annulla (dopo la scelta i tasti spariscono): rifiuti, espulsione, trasferimento, cambio date e tipo camera, ritiro di una richiesta, cancellazione e uscita dalla camera, decisioni dello staff.
- Valore scritto dopo un tasto: `/nome_camera` senza nome chiede di scriverlo nel messaggio successivo, senza ripetere il comando (attesa di 10 minuti, slot unico `tg_expect_<chat_id>` in Redis, tipo `command`; un comando o un tasto la annulla).
- Staff: `/mostra_coda` e le azioni `trasferimento`/`cancellazione`/`modifica_data`/`modifica_tipo` senza id mostrano la coda con i tasti Approva / Rifiuta per ogni richiesta.
- Notifiche: invito o richiesta di adesione e proposta di trasferimento ricevuti (Accetta / Rifiuta), proposta di cessione del biglietto (Accetta / Rifiuta / Apri sul sito, dalla v1.144.0), nuova richiesta in coda per lo staff (Approva / Rifiuta), avvisi del programma ("🔕 Non avvisarmi più", "🔕 Non avvisarmi più del programma").

Funzionamento: ogni tasto porta nel `callback_data` un comando del bot (`app/services/bot_keyboard.py`, prefissi `c:` esegui, `m:` menu che si riscrive, `k:` chiedi conferma, `y:` confermato, `x` annulla; un comando oltre i 64 byte va in cache Redis per 7 giorni e il tasto porta un gettone). Al tocco `_handle_callback_query()` costruisce un messaggio con quel comando e lo passa a `process_message()` (`app/bot/dispatch.py`), lo stesso percorso dei messaggi scritti: stessi controlli di permesso e di stato. Un `callback_data` manipolato equivale quindi a un comando scritto a mano. Staff › Programma usa i suoi callback `sp:` (vedi sotto), le foto Live i callback `lp:` (vedi "Foto Live agli infopoint"). `notify_user()` accetta `telegram_buttons_fn` per allegare tasti a una notifica.

### Testo dei tasti (v1.140.0)

Ogni voce del menu ha un nome per lingua, che è il comando da scrivere (`name_it`/`name_en`, senza spazi: `/lamiastanza`), e un testo del tasto per lingua (`label_it`/`label_en`, spazi ammessi: "La mia camera"). Il testo del tasto compare sul pulsante, nell'elenco del menu e nel percorso in cima al messaggio. Se è vuoto, il bot usa il nome con `_` al posto degli spazi e l'iniziale maiuscola (`nome_camera` → "Nome camera"). Si imposta in Telegram › Menu, campi "Testo del tasto (IT/EN)"; scegliendo un'azione dal registro i campi si riempiono con il testo predefinito (`ACTION_REGISTRY[gruppo][azione]['button']`). L'elenco di Telegram › Menu mostra il testo del tasto e sotto i due comandi. La funzione che decide il testo è `display_name()` in `app/bot/tree.py`.

### Avvisi del programma evento

- `/smetti_<id>`: disattiva gli avvisi Telegram della voce `<id>` del programma (è il tasto "🔕 Non avvisarmi più" dei messaggi "tra 15 minuti" e "tra 5 minuti"); `/smetti` da solo li disattiva per tutte le voci non ancora iniziate. Dalla v1.144.0 ogni avviso ha anche il tasto "🔕 Non avvisarmi più del programma" (`/smetti`). Gestito come comando universale in `app/bot/general.py` (`UNIVERSAL_COMMANDS`), prima della navigazione ad albero; logica in `stop_reminders()` (`app/services/schedule_alerts.py`).
- Voce principale "🔕 Avvisi del programma" (`generale.avvisi_programma`, dalla v1.144.0): visibile solo con avvisi attivi su voci non ancora iniziate (condizione `has_schedule_reminders`). Elenca le voci (al massimo 10, poi "e altri N") e ha il tasto per spegnerli tutti, con conferma.
- Gli avvisi (15 minuti prima, 5 minuti prima, all'inizio) partono solo per chi li ha chiesti dal tasto "Avvisami via Telegram" nella pagina della voce. Li manda un job RQ ogni minuto (`scheduled_reminders_job`, coda `low`, seminato da `rq_worker.py`): serve il worker attivo. Le voci annullate non mandano avvisi.

### Staff › Programma (tasti inline)

Percorso del menu: `/staff` → `/programma` → `/elenco` (directory `programma` con permesso `event.manage`, seminata da `init-setup.py:seed_staff_schedule_menu()`, che sposta `event.rooms.manage` sulla sottodirectory `camere`; dalla v1.128.0 `seed_infopoint_live_menu()` toglie il filtro dalla directory `staff`, visibile a chi vede almeno una sua voce: vedi "Visibilità delle directory"). L'azione apre un menu a **tasti inline**: un solo messaggio che il bot riscrive a ogni tocco (`editMessageText`), con Indietro e Chiudi.

- Evento (solo se più di uno in corso o in arrivo) → giorno → sala (con il numero di voci) → voce → azione.
- **Annuncia**: dopo conferma pubblica la voce (IT + EN) nei canali con "Annunci programma" (`announce_entry`, coda `low`).
- **Annulla voce**: dopo conferma la segna annullata (`is_cancelled`): resta nel programma barrata con l'etichetta "Annullata", gli avvisi 15/5/0 minuti non partono più. **Ripristina** la riporta in programma.
- **Ritarda**: tasti +5/10/15/30/60 minuti oppure si scrive solo il numero di minuti (es. `180` = 3 ore, da 1 a 1440).
- **Rimanda**: si sceglie il giorno (da quello attuale della voce, o da oggi se è già passato, fino all'ultimo consentito dal programma), poi l'ora da una griglia di 24 tasti e i minuti (00, 15, 30, 45). In alternativa si scrive l'orario (`18:30`, `18.30`, `1830` o `18`) mentre è aperta la griglia. La durata resta la stessa.
- **Cambia sala**: tasti con le sale dell'evento.
- **Togli segnalazioni**: toglie le etichette di variazione.

Le variazioni passano da `app/services/schedule_changes.py` (lo stesso codice dell'editor admin) e avvisano sempre i canali con "Variazioni programma" e chi ha chiesto l'avviso per la voce; togliere le segnalazioni avvisa solo se la voce era annullata. Orari nel fuso di sistema, come in admin. L'attesa di un valore scritto (minuti o orario) dura 10 minuti (slot unico `tg_expect_<chat_id>` in Redis, tipo `schedule`); un comando `/...` o un altro tasto la annulla. Codice in `app/services/schedule_bot.py` (formato dei `callback_data` descritto in testa al file); il webhook smista i `callback_query` in `_handle_callback_query()`.

### Visibilità delle directory (v1.128.0)

Regola in `node_visible()` / `directory_has_visible_child()` (`app/bot/tree.py`), usata da elenco del menu ed esecuzione:
- ogni voce ha i suoi filtri (permesso, `hide_if`, `visibility_condition`, filtri delle camere) più il `min_permission` dell'azione in `ACTION_REGISTRY` (prima controllato solo all'esecuzione);
- una directory **con figli** (separatori esclusi) è visibile solo se almeno un figlio è visibile, in modo ricorsivo. Entrare in una directory senza figli visibili dà `staff_unauthorized` (esclusa la directory di gestione camera, che tiene il suo messaggio "nessuna camera attiva");
- una directory **senza figli** mantiene la visibilità data dai suoi filtri.

Effetto sulla directory Staff: senza filtro proprio, la vede chi ha almeno una sua voce (camere `event.rooms.manage`, programma `event.manage`, foto infopoint `infopoint.photo`). La Media Crew vede Staff con la sola voce foto infopoint; lo staff senza nessuna di queste voci (es. Cassa) non vede più una directory Staff vuota. `seed_infopoint_live_menu()` (idempotente) copia il vecchio filtro della directory (permesso o `is_staff`) sui figli che non ne avevano uno e lo toglie dalla directory.

### Foto Live agli infopoint (v1.128.0)

Invio di foto alle TV dell'infopoint (regole complete in `README-INFOPOINT.md`, "Foto Live"). Codice in `app/services/live_photo_bot.py` (testi IT/EN in `TEXTS`, motivi di rifiuto da `live_photo_service.reason_message` con `_()` nella lingua dell'utente).

| Voce | Dove | Filtro |
|---|---|---|
| `foto_infopoint` / `infopoint_photo` 📸 | Staff (`ACTION_REGISTRY['staff']['foto_infopoint']`) | `permission='infopoint.photo'`, `min_permission='infopoint.photo'` |
| `manda_foto` / `send_photo` 📸 | radice (`ACTION_REGISTRY['generale']['foto_infopoint']`) | `visibility_condition='can_send_live_photo'`: utente che in quel momento può mandare foto come pubblico per un evento (`current_event_for(user, 'public')`); condizione anche nel form admin del menu ("Può mandare foto Live agli infopoint (pubblico)") |

- La voce apre la **modalità foto** (`tg_photo_mode_<chat_id>` in Redis, `{event_id, source}`, 30 minuti rinnovati a ogni foto). Più eventi possibili: il bot chiede quale. Il pubblico che non ha ancora accettato il regolamento dell'evento vede l'avviso con il link e "✅ Ho letto e accetto". Scrivere `/manda_foto` quando non si può inviare dà il motivo (es. profilo pubblico privato, invio bloccato).
- Foto (anche come file) in modalità: il webhook controlla l'idoneità (rifiuto immediato con il motivo), accoda `process_live_photo_job` sulla coda RQ `high`, che salva con `save_from_telegram` e manda l'esito solo a foto salvata ("Foto ricevuta e pubblicata" / "Foto ricevuta: andrà in onda dopo il controllo" / motivo del rifiuto). Un errore di sistema risponde "Non è stato possibile salvare la foto… Lo staff è stato avvisato" senza 500 (Telegram non ripete l'update) e invia `send_staff_alert` (al massimo uno ogni 5 minuti per tipo); senza worker sulla coda `high` il mittente riceve "Foto in coda" e lo staff la segnalazione. Dettagli in README-INFOPOINT.md. Foto senza modalità: invito a toccare la voce 📸. Testo libero in modalità: promemoria (dopo i flussi programma, registrazione e valore atteso, che hanno la precedenza).
- Album: didascalia del primo elemento in cache per `chat + media_group_id` per 10 minuti e applicata agli elementi senza didascalia, anche a quelli già salvati se l'elemento con la didascalia arriva dopo; i job possono girare in qualsiasi ordine.
- Foto senza didascalia: appena la foto arriva il bot chiede una descrizione, con il tasto "➖ Nessuna descrizione"; il testo successivo, entro il tempo impostato per l'evento, la completa (v1.140.1, dettagli in README-INFOPOINT.md).
- La modalità si chiude con un comando `/...`, con "🚪 Esci dalla modalità foto" e con i callback `sp:`.
- Moderatori (`infopoint.moderate` o `admin.all`, Telegram collegato, account attivo): anteprima della foto in attesa con i dati e Pubblica / Rifiuta; il primo che decide vince e tutti i messaggi si riscrivono con l'esito (`infopoint_live_mod_messages`). Le anteprime partono da `notify_moderators_job` e ogni riscrittura da `close_mod_messages` (job sulla coda `low`): esito, eliminazione ("Eliminata da X", qualunque stato, dal sito o dal bot), evento cancellato, GDPR ("🔒 Foto rimossa (richiesta privacy)", senza dati personali). Le decisioni dal sito usano `after_moderation(photo)` per aggiornare gli stessi messaggi e avvisare il mittente.

Callback `lp:` (gestiti da `live_photo_bot` dentro `_handle_callback_query()`; ogni callback ricontrolla permessi e proprietà, un callback manipolato viene rifiutato):

| Callback | Azione |
|---|---|
| `lp:ev:<s\|p>:<event_id>` | scelta dell'evento (staff / pubblico) |
| `lp:acc:<event_id>` | accettazione del regolamento, poi ingresso in modalità foto |
| `lp:mine` | ultime 10 foto staff dell'utente con stato e tasto 🗑 (richiede `infopoint.photo`) |
| `lp:exit` | esce dalla modalità foto |
| `lp:del:<id>` | domanda di conferma dell'eliminazione (solo foto staff dell'utente) |
| `lp:dy:<id>` / `lp:dn:<id>` | conferma / annulla l'eliminazione |
| `lp:pub:<id>` / `lp:rej:<id>` | pubblica / rifiuta (solo `infopoint.moderate`; "Foto già moderata da X" se decisa; "Foto rimossa (richiesta privacy)" se nascosta dal GDPR) |

---

## 6bis. Comandi di autogestione camere (self-service)

Oltre ai comandi statici visti sopra, il bot espone un albero di navigazione dinamico (`BotMenuNode`/`BotMenuService`, gestito da Admin → Bot Telegram → Menu) con un ramo dedicato alla gestione delle stanze. Non vanno registrati su BotFather: compaiono e spariscono a runtime a seconda dello stato dell'utente, e sono documentati qui per chi lavora sul codice.

Ogni nodo dell'albero ha un nome italiano e uno inglese (`BotMenuNode.name_it`/`name_en`) e la risoluzione dei comandi accetta entrambi, qualunque sia la lingua impostata nel bot: ogni comando di base qui sotto funziona anche nella forma inglese (`/available_rooms`, `/respond_invite`, `/respond_request`, `/respond_transfer`, `/invite`, `/transfer`, `/cancel_room`, `/leave`, `/remove`, `/room_name`, `/join_mode`, `/hide_from_list`, `/hide_dates`, `/show_dates`, `/show_rooms_type`, `/room_notifications`, `/room`, `/manage`). Fanno eccezione le scorciatoie dinamiche con l'ID generate negli elenchi (`/invita_<id>`, `/richiedi_<id>`, `/accetta_*`, `/rifiuta_*`, `/conferma_*`, ecc.): sono scritte in italiano nel codice del bot e arrivano così anche agli utenti in inglese.

**Inviti e adesioni** (azioni direttamente sotto `/stanza`, gruppo `stanza_ricerca`; il nodo `/stanza/cerca` non esiste più, vedi "`/cerca` rimosso" più sotto):

| Comando | Visibile quando | Cosa fa |
|---|---|---|
| `/camere_libere` | non hai né possiedi una camera | Elenca le camere pubbliche con posti liberi (`/richiedi_<id_camera>`) |
| `/rispondi_invito` | hai almeno un invito ricevuto in sospeso | Elenca gli inviti ricevuti (`/accetta_invito_<id>` / `/rifiuta_invito_<id>`) |
| `/rispondi_richiesta` | sei proprietario e hai richieste di adesione in sospeso | Elenca le richieste ricevute (`/accetta_richiesta_<id>` / `/rifiuta_richiesta_<id>`) |
| `/rispondi_trasferimento` | hai una proposta di trasferimento ricevuta in sospeso | Elenca la/le proposte (`/accetta_trasferimento_<id>` / `/rifiuta_trasferimento_<id>`) |

**Gestione della propria camera** (`/stanza/gestione`, visibile solo se hai una camera attiva; un ospite vede solo `/uscita`):

| Comando | Ruolo richiesto | Cosa fa |
|---|---|---|
| `/invita <id_member>` | proprietario | Crea un invito in sospeso che l'utente accetta dal bot. Senza argomenti (voce di menu "Invita") mostra il tasto "📨 Scegli la chat", che manda invece un messaggio d'invito monouso |
| `/trasferimento` | proprietario, se non bloccato dallo staff | Senza argomenti elenca prima i membri della camera poi gli utenti senza camera (`/trasferimento_u<id utente>`) |
| `/cancellazione` → `/conferma_cancellazione` | proprietario, se non bloccato dallo staff | Richiede conferma esplicita prima di cancellare la camera |
| `/uscita` → `/conferma_uscita` | ospite (non proprietario) | Richiede conferma esplicita prima di lasciare la camera |
| `/espelli` | proprietario, se ci sono ospiti | Elenca gli ospiti attivi (`/espelli_u<id utente>`) |
| `/nome_camera <testo>` | proprietario | Imposta il nome personalizzato della camera |
| `/modalita_adesione`, `/nascondi_lista`, `/nascondi_date` | proprietario | Impostazioni della camera (join mode, visibilità in lista pubblica, visibilità date) |
| `/date_disponibili`, `/elenco_camere` | proprietario | Mostrano rispettivamente le date e le tipologie disponibili per un cambio |
| `/notifiche_camera` | c'è almeno una notifica ricevuta in sospeso (invito, richiesta o trasferimento) | Riepilogo raggruppato con il comando per soddisfare ciascuna |
| `/ritira <id>` | proprietario/ospite, a seconda del tipo | Ritira una richiesta/invito/proposta che hai inviato tu, prima che l'altra parte risponda. È l'unico di questa tabella registrato come scorciatoia universale, raggiungibile da qualunque punto del menu, ma **solo nella forma italiana**; il nome inglese `/withdraw` funziona solo dalla posizione corrente nel menu o come percorso assoluto completo, come gli altri comandi |

Note d'implementazione:
- Dalla v1.89.0 i comandi dinamici qui sotto non compaiono più nel testo: sono i tasti inline degli elenchi (vedi "Tasti inline in tutto il bot").
- I comandi `/accetta_*`, `/rifiuta_*`, `/invita_<id>`, `/richiedi_<id>`, `/trasferimento_u<id utente>`, `/espelli_u<id utente>`, `/conferma_*` sono scorciatoie dinamiche generate inline negli elenchi sopra: richiamano la stessa logica di dominio della sintassi manuale corrispondente (`<comando> <id> [rifiuta|reject]`, senza argomento = approva), che resta sempre disponibile. A differenza dei comandi di base, queste scorciatoie sono riconosciute da un'espressione regolare fissa in italiano e non vengono mai tradotte.
- `trasferimento`/`cancellazione` (e in generale ogni azione di `gestione`) rispettano il blocco `EventRoom.self_service_locked` impostato dallo staff su una singola camera; `trasferimento`/`cancellazione`/`date_change`/`type_change` hanno anche un flag dedicato `EventRoomSettings.*_enabled_for_users` che li disabilita per l'intero evento.
- Il nome mostrato negli elenchi è un link cliccabile alla vetrina pubblica (`shop.public_user_profile`) solo se l'utente ha un profilo approvato e visibile in lista pubblica; altrimenti resta testo semplice.

---

### Revisione lotto 2 (v1.141.0)

- **Paginazione.** Gli elenchi lunghi (coda staff, ricerca, camere libere, inviti e richieste, destinatari del trasferimento) mostrano 10 voci per pagina con i tasti "‹ Precedenti" e "Successivi ›". Un messaggio oltre i 4096 caratteri viene diviso in più invii. Il programma staff ha un tetto al numero di tasti.
- **Stato di attesa unico.** Per ogni chat esiste una sola attesa di testo (valore dopo un tasto, valore del programma, descrizione della foto Live). Ogni tasto e ogni comando scritto la azzera.
- **Richieste di adesione.** Si decidono per id: `/accetta_richiesta_<id>` e `/rifiuta_richiesta_<id>`. I vecchi comandi per numero tessera decidono solo quando c'è una sola richiesta, altrimenti mostrano i tasti. `/aggiungi_` è un alias di `/invita_`. Il vecchio comando controlla anche il blocco della camera.
- **Cancellazione e impostazioni camera.** La cancellazione dal bot applica gli stessi controlli del sito. L'esito delle quattro impostazioni viene verificato. Gli errori dei servizi escono nella lingua dell'utente.
- **Comandi dall'albero.** Le notifiche staff e il testo per chi ha già una camera costruiscono i comandi dall'albero dei menu (`bot_tree.staff_command_hints`). Se la lettura dell'albero fallisce la notifica parte senza tasti. La voce lingua è disponibile da ogni cartella e `/lingua` non distingue maiuscole.
- **Biglietto e profilo.** Il QR è quello del sito; se non si può generare, il bot lo scrive (`qr_unavailable`). Nome evento, username, nome e cognome sono escapati. Il profilo si legge dall'ultima versione, la location dall'evento del biglietto. Un testo fisso vuoto mostra il menu. I messaggi della modalità foto hanno il tasto Home.
- **Tocchi e `/start`.** Un doppio tocco non duplica il menu ("message is not modified"). La risposta al tasto parte dopo l'esecuzione e l'errore compare anche nel toast. `/start` passa da un router: link di collegamento, payload sconosciuto da una chat collegata porta al menu, prefissi `inv_` e `tr_` riservati ai lotti 4 e 5. Collegarsi da una chat nuova avvisa la chat vecchia. Nei gruppi le chat non collegate non ricevono risposta.
- **Cessione del biglietto.** `respond_to_ticket_transfer` fa commit e rilegge la riga con `with_for_update().populate_existing()` prima di controllare lo stato. Una seconda risposta sullo stesso trasferimento ottiene "già gestita".

### Evento attivo (v1.142.0)

Un utente può avere biglietti pagati o camere su più eventi non conclusi. Il bot lavora su uno solo, l'evento attivo (`app/bot/active_event.py`).

- **Candidati.** `candidate_events(user)`: eventi con almeno un ordine biglietto pagato o una camera attiva dell'utente, ordinati per data di inizio e id. Il risultato, insieme all'evento attivo risolto, si calcola una volta per richiesta e si tiene in `request.environ` (mai in `flask.g`, che nei test sopravvive tra richieste). Il memo vale solo nelle richieste del blueprint `telegram` (webhook e pagine di collegamento): il `test_request_context` che il worker RQ tiene aperto per tutta la vita del processo ha endpoint `shop.index`, quindi lì non si memorizza nulla. `set_active_event` scarta entrambi.
- **Risoluzione.** `get_active_event(user)` restituisce l'evento salvato in `User.telegram_active_event_id` se è ancora tra i candidati, altrimenti l'evento predefinito per le camere, altrimenti il primo candidato. Non scrive sul DB. `has_choice(user)` è vero con più di un candidato.
- **Scelta.** `/evento` (alias `/event`) mostra i candidati a pagine, con il segno ✅ su quello attivo. `/evento_<id>` salva la scelta, azzera la posizione nell'albero e mostra la home. Il comando può arrivare da un tasto: `set_active_event` rifiuta un evento che non è tra i candidati dell'utente (`event_pick_invalid`). `/home` e i sottomenu mostrano in cima l'intestazione con l'evento attivo e un tasto "Cambia evento", solo se l'utente ha più di un candidato. L'id evento è cancellato dall'anonimizzazione GDPR.
- **Cosa lo segue.** Camere (`room_event`: l'evento attivo solo se la gestione camere è `internal`), `/biglietto` (`active_ticket_order`: ordine pagato più vecchio sull'evento attivo), `/location`, Staff › Programma (`schedule_bot.start` apre direttamente i giorni dell'evento attivo, se ha un programma, con il tasto per tornare all'elenco). Le condizioni di visibilità `valid_ticket` e `valid_membership` usano l'evento attivo anche con gestione camere esterna. Senza evento attivo `/location` mostra il prossimo evento attivo del portale.

### Ordini e QR (v1.142.0)

- `/ordini` elenca tutti gli ordini biglietto pagati di eventi non conclusi, dal più recente, a pagine da 10 (`‹ Precedenti` / `Successivi ›`, comando assoluto del nodo con `p<N>`). Ogni ordine ha il tasto `📸 QR #<order_uid>` (stringa `order_qr_button`) che manda `/qr_<id>`.
- `/qr_<id>` è un comando universale (`is_qr` / `handle_qr` in `UNIVERSAL_COMMANDS`) e manda il QR con `send_ticket_qr(ctx, order)`, la stessa funzione di `/biglietto`. Il comando può arrivare da un tasto, quindi controlla sempre che l'ordine sia dell'utente, `paid`, `order_kind='standard'`, con una riga biglietto e di un evento non concluso; altrimenti risponde `no_tickets`.

### Revisione lotto 4 (v1.143.0)

- **Tasti per id utente.** Espulsione e trasferimento usano `/espelli_u<id>` e `/trasferimento_u<id>`, con l'id interno dell'utente, così il numero tessera degli altri non compare nei tasti. Nell'elenco del trasferimento compaiono anche i soci non ancora ammessi. `/trasferimento_u<id>` accetta solo chi compare in quell'elenco (`_transfer_candidates`): per un id fuori elenco risponde "Nessun utente trovato" senza dire altro. I comandi scritti a mano con il numero tessera restano, e sono l'unica via per un profilo privato.
- **`/cerca` rimosso.** L'elenco degli utenti senza camera non c'è più: si invita dalla chat (sotto) o col numero tessera. I nodi di menu `cerca` sono cancellati dalla migrazione `a4c8e2f6b1d3`.
- **Importi nei cambi.** Cambio date e cambio tipo mostrano l'importo da pagare o il credito che torna prima della conferma (`/conferma_data_*`, `/conferma_tipo_<id>`). Le voci dei cambi non compaiono nel menu se lo staff ha disattivato la funzione per l'evento.
- **Invita con la camera al completo (v1.144.2).** Se gli occupanti attivi hanno raggiunto la capienza (`EventRoom.free_places` a 0), "Invita" non compare in Gestisci la camera, `/invita` senza argomento risponde che la camera è al completo senza il tasto per scegliere la chat e la richiesta inline non dà risultati. L'ingresso dal messaggio d'invito era già bloccato da `invite_link_block_reason`.
- **Chiedi di entrare (v1.144.1).** La voce `richiedi` non compare più nel menu: faceva lo stesso lavoro di "Camere libere" ma chiedeva il numero tessera del proprietario. `/richiedi` senza argomento mostra l'elenco delle camere libere; `/richiedi <numero tessera>` scritto a mano funziona ancora. Il testo di "Invita" non cita più il numero tessera.
- **Richiesta di adesione.** Dall'elenco delle camere libere, il tasto di richiesta avvisa che il proprietario riceverà il contatto Telegram di chi la fa e chiede conferma (`/conferma_richiedi_<id camera>`). Il messaggio al proprietario riporta nome, link al profilo pubblico se esiste, `@username` e link `tg://user?id=`. Le richieste fatte dal sito non condividono alcun contatto.
- **Invito dalle chat.** La voce di menu "Invita" mostra il tasto "📨 Scegli la chat", che apre il selettore di Telegram (inline mode) limitato alle chat private; `handle_inline_query` restituisce l'invito solo se `chat_type` è `sender` o `private`. Ogni richiesta inline crea un gettone nuovo, prima ancora della scelta della chat. Il gettone vale 7 giorni e si consuma al primo ingresso riuscito; un rifiuto per requisiti mancanti lo lascia valido. L'invitato riceve il messaggio con il tasto Accetta. Il comando scritto `/invita <n>` resta diverso: crea un invito in sospeso che la persona accetta dal bot. I requisiti si controllano al momento dell'accettazione. Il proprietario riceve un avviso con i tasti Accetta ed Espelli. Chi non ha collegato l'account passa dal deep link `/start inv_<gettone>`: collega l'account e tocca di nuovo Accetta. Il gettone si annulla se la camera cambia proprietario. Il webhook gestisce `inline_query` (`app/bot/room_invite_link.py`).
- **Rifiuto staff con motivo.** Il tasto Rifiuta della coda (e quello delle notifiche staff) non chiede più conferma: risponde `staff_reject_reason_prompt` e mette il bot in attesa del testo. Il testo libero diventa il motivo (massimo 500 caratteri) e arriva a chi ha fatto la richiesta; il tasto "Rifiuta senza motivo" manda `<comando> <id> rifiuta -`. Il prompt compare solo se la richiesta è ancora `pending_staff_approval`. Approva resta con conferma. In `dispatch.py` il primo token del comando in attesa è la sola prima parola, perché il comando atteso ora ha più parole.

**Operazioni di deploy.**
1. In BotFather attivare l'inline mode su entrambi i bot (`/setinline`, con un testo segnaposto).
2. Registrare di nuovo il webhook (Comunicazioni › Telegram › Registra webhook): `allowed_updates` ora include `inline_query`. Controllare con `getWebhookInfo`.
3. `python upgrade-db.py` per la migrazione `a4c8e2f6b1d3`.

### Revisione lotto 5 (v1.144.0)

- **Cedi il biglietto.** Voce principale "🔁 Cedi il biglietto" (`generale.cedi_biglietto`, `/cedi`, in inglese `/transfer_ticket`) con la condizione `has_transferable_ticket`: compare se l'utente ha un biglietto pagato di un evento non ancora iniziato che può cedere, oppure una proposta classica ancora aperta, così da arrivare a Ritira. Con più biglietti chiede quale. Lo stesso percorso parte dal tasto "🔁 Cedi il biglietto" sotto la foto del QR di `/biglietto`; con una cessione in corso al suo posto c'è Ritira. Codice in `app/bot/ticket_transfer.py`, regole della cessione solo in `app/ticket_transfer_service.py`.
- **Scelta della chat.** `/cedi_<id ordine>` mostra "📨 Scegli la chat" (`switch_inline_query_chosen_chat`, query `cessione <id>`, solo chat private) e "🔎 Cerca per email o username". Il messaggio mandato in chat porta il tasto Accetta (`tc:<gettone>`). Il gettone sta in Redis per 7 giorni e mai oltre l'inizio dell'evento; il contatore per ordine `tg_ticket_offer_gen_<id>` dura più di ogni gettone. Un gettone nuovo fa solo ripartire la durata del contatore, senza riscriverne il valore; Ritira lo alza con un INCR atomico, quindi un messaggio creato nello stesso momento non può riportarlo indietro. "↩️ Ritira la cessione" (`/ritira_cessione_<id>`, con conferma) prende il lock sull'ordine, invalida tutti i messaggi mandati e ritira la proposta classica aperta, anche se è già in coda staff. Se chi riceve ha appena accettato, risponde che è troppo tardi (`tt_withdraw_too_late`).
- **Accetta in chat.** Il tocco crea la cessione verso chi tocca e la accetta subito (`create_ticket_transfer(..., notify=False)` e `respond_to_ticket_transfer`), con il lock sull'ordine e i controlli del sito. Con l'approvazione staff attiva per l'evento la cessione va in coda. Senza quota valida la proposta resta in attesa e chi la riceve ha il tasto per `/tickets/transfers/received`, dove rinnova e accetta. Chi non ha collegato il bot passa dal deep link `/start tc_<gettone>`. Dopo l'esito il messaggio in chat perde il tasto. Il gettone si consuma quando l'Accetta crea la cessione; un tentativo rifiutato (es. chi tocca ha già un biglietto) lo lascia valido. Accettando dal deep link il messaggio in chat non si può modificare e tiene il tasto: dopo un esito senza quota, un nuovo tocco di chi l'ha accettato rimanda di nuovo al sito per il rinnovo (`tg_ticket_offer_wait_<gettone>`). Se è chi cede a non poterlo più cedere, chi riceve legge "Questa cessione non è più disponibile" e non l'errore scritto per il proprietario. Un errore imprevisto dopo la creazione annulla la cessione appena creata e il gettone resta valido per riprovare.
- **Ricerca per email o username.** Il tasto Cerca (`/cerca_cessione_<id>`) chiede il testo e lo passa a `/cedi_<id> <testo>`. Servono almeno 3 caratteri oppure un'email completa; il numero tessera (8 cifre) non si cerca. I risultati vengono da `find_transfer_candidate`: un tasto per persona con il solo nome (`public_name` solo se il profilo è pubblico, altrimenti username, come l'autocompletamento del sito; `/cedi_<id>_u<id utente>`), poi la conferma `/conferma_cedi_<id>_u<id utente>`, che ripete tutti i controlli sotto lock e crea una proposta classica. Email e numero tessera non compaiono mai nella risposta, e un secondo tocco su Conferma trova la proposta aperta senza crearne un'altra. La tessera mancante non blocca la proposta, come sul sito.
- **Proposte ricevute.** L'avviso Telegram "ti ha proposto il biglietto" ha i tasti Accetta, Rifiuta (con conferma) e "🌐 Apri sul sito" al posto del link da copiare. `/accetta_cessione_<id>` e `/rifiuta_cessione_<id>` seguono l'ordine dei controlli di `transfer_respond`: stato della proposta, requisiti di chi riceve, quota per ultima (senza quota risponde col tasto per il sito). Una proposta di altri, già chiusa o inesistente dà sempre lo stesso messaggio. `/biglietto` elenca anche le proposte in attesa con i tasti; senza biglietti propri mostra solo quelle.
- **Niente doppioni.** Il bot non manda un suo messaggio a chi riceve già su Telegram l'avviso del servizio per lo stesso esito (`_service_notifies_on_telegram`, stesso controllo di `notify_user`). Cessione eseguita: avvisa il servizio, il bot scrive solo a chi ha spento le notifiche Telegram. Coda staff: il servizio avvisa lo staff, il bot scrive a chi cede e a chi riceve. Rifiuto: a chi cede scrive il servizio, a chi ha rifiutato il bot.
- **Avvisi del programma.** Voce "🔕 Avvisi del programma" e tasto per spegnere tutti gli avvisi: vedi "Avvisi del programma evento".
- **Rimanda dal programma staff.** Griglia delle ore (`sp:ph:<voce>:<giorno>:<HH>`) e dei minuti (`sp:pt:<voce>:<giorno>:<HHMM>`): vedi "Staff › Programma".
- **Username proposti.** Nella registrazione dal bot compaiono come tasti (`rg:s<n>`) fino a 4 username validi e liberi ricavati dal nome Telegram, anche dopo un errore sullo username.

**Operazioni di deploy.** `python upgrade-db.py` per le migrazioni `b5d9f3a7c2e1` (voce Avvisi del programma) e `c6e2a8d4f1b9` (voce Cedi il biglietto), poi `printf '3\n' | docker exec -i connet_web python init-setup.py`. Il webhook non cambia: `inline_query` è già attivo dal lotto 4.

---

## 7. Invio messaggi dal portale

### Lingua dei messaggi agli utenti (v1.109.2)

I messaggi Telegram inviati a un utente (camere, cessione biglietto, solleciti e annullamenti del cron) escono sempre nella lingua del suo profilo, mai in quella della pagina o dell'utente che ha innescato l'invio. Regole per i nuovi messaggi:

- testo con `_()` e segnaposto nominati (`_('... %(room_name)s ...', room_name=...)`), mai f-string dentro `_()`;
- il testo va costruito in una funzione senza argomenti passata come `telegram_text_fn` a `notify_user`, che la valuta dentro `recipient_locale(lingua del destinatario)`; i nomi letti dai modelli (evento, camera, livello) vanno avvolti in `recipient_text`;
- il markup HTML di Telegram (`<b>`, link) resta nella stringa tradotta; le etichette dei tasti (`bot_keyboard.button(_('✅ Accetta'), ...)`) si traducono nella stessa funzione.

### Escape HTML e lingua dello staff (v1.110.5)

- I messaggi usano `parse_mode=HTML`: un `<`, `>` o `&` in un valore scritto da utenti o staff (motivazione di un rifiuto, nome camera, nickname, note) farebbe rifiutare il messaggio a Telegram ("can't parse entities"). Il markup (`<b>`, `<i>`, `<a href>`) sta solo nei msgid; i valori interpolati vanno escapati.
- Nei testi costruiti con `_()` valutati da `notify_user` (`telegram_text_fn`), `notify_staff_telegram_queue` e `notify_user_telegram` l'escape è automatico: `gettext()` di `app/utils/i18n.py` (importato come `_` nei moduli che costruiscono messaggi) dentro `telegram_html_mode()` escapa i valori testuali dei segnaposto e non li riescapa se annidati. Niente `%` né `.format()` sul risultato di `_()` con valori utente: passare sempre i segnaposto come argomenti nominati.
- Fuori da quei blocchi (f-string, `send_telegram_message` diretto) usare `tg_escape(valore)` (`app/utils/i18n.py`, riesportato da `app/telegram_service.py`) o `html.escape(str(valore), quote=False)`.
- Ripiego: `send_telegram_message`, `edit_telegram_message` e `send_telegram_photo`, se Telegram risponde 400 "can't parse entities", rinviano una sola volta il testo senza tag (entità decodificate) e scrivono un warning.
- Staff: `notify_staff_telegram_queue(messages, command_hints, permission_slug)` riceve `messages` come funzione senza argomenti con `_()` e la valuta per ogni destinatario dentro `recipient_locale` (lingua del suo profilo, `it` se manca); il dict `{'it','en'}` resta accettato. `command_hints` resta un dict per lingua. La mail alla casella condivisa MAIL_SALES e `send_staff_alert` (avvisi tecnici al gruppo staff) restano in italiano.

### Messaggio singolo (sincrono)

```python
from app.telegram_service import send_telegram_message

send_telegram_message(chat_id, "<b>Testo HTML</b>", parse_mode='HTML')
```

### Allerta staff (gruppo)

```python
from app.telegram_service import send_staff_alert

send_staff_alert("Messaggio urgente per lo staff")
```

Al messaggio viene anteposta l'intestazione `🚨 SISTEMA WILDOUT 🚨` (stringa letterale nel codice, non ancora aggiornata al rebranding ConNet Suite). Con `DEBUG=True` (sviluppo) viene anteposto anche il tag `🧪 SVILUPPO 🧪` e l'oggetto email diventa `[WildOut][SVILUPPO] Segnalazione staff`; in produzione (`DEBUG=False`) il messaggio resta invariato. Il tag indica l'ambiente di provenienza, perché i due host inviano allo stesso gruppo Telegram e alla stessa casella email. Oltre al gruppo Telegram, per default (`also_email=True`) la funzione invia una email a `MAIL_LOGS` (fallback `MAIL_SALES`). È la funzione usata da ~40 call site per gli avvisi allo staff, quindi ogni segnalazione arriva su entrambi i canali senza cablarli punto per punto. `also_email=False` si passa solo per le informazioni di routine (es. "broadcast completato con successo"), dove un'email sarebbe rumore.

### Allerta ai soli admin (DM privato, non il gruppo Staff)

```python
from app.telegram_service import notify_admins_telegram_alert

notify_admins_telegram_alert("Testo dell'alert")
```

A differenza di `send_staff_alert` (gruppo Staff, visibile a tutti), questa funzione manda un DM 1:1 a ogni utente con `telegram_chat_id` collegato **e** permesso `admin.all`. Si usa per le operazioni sensibili da non mostrare a tutto lo staff (oggi: l'anonimizzazione GDPR, vedi `README-GDPR.md`); l'intestazione anteposta è `🔒 GDPR`.

### Broadcast massivo (asincrono)

```python
from app.telegram_service import send_mass_telegram

chat_ids = [123456, 789012, ...]  # lista di chat_id
send_mass_telegram(chat_ids, "<b>Annuncio a tutti</b>")
```

Viene accodato su Python-RQ (coda `low`, `job_queues.low.enqueue`, vedi anche `CLAUDE.md` sezione "Job asincroni") e gira nel worker RQ, non in un thread del processo web, con rate-limiting a 20 msg/sec (limite Telegram: 30/sec). Al termine invia un report al gruppo staff (`also_email=False`, informazione di routine).

### Canali Telegram

Tabella `telegram_channels` (`TelegramChannel`: nome, `chat_id`, attivo, `schedule_alerts`, `announcements`), gestita in `/admin/communications/telegram` (card "Canali Telegram", permesso `admin.settings`): aggiunta, modifica, eliminazione e messaggio di prova. Il bot va aggiunto come **amministratore** del canale; codice `@nomecanale` (canali pubblici) o id numerico `-100…`. Nello stesso pannello il destinatario "Uno o più canali Telegram" pubblica un messaggio nei canali scelti (`telegram.send_global_msg`, variabili di personalizzazione vuote). I canali con "Variazioni programma" ricevono automaticamente (IT + EN) gli avvisi quando una voce del programma viene ritardata, rimandata, annullata o cambia sala (`notify_schedule_change`); quelli con "Annunci programma" ricevono gli annunci mandati dallo staff dal bot (Staff › Programma › Annuncia).

### Foto/QR Code

```python
from app.telegram_service import send_telegram_photo

send_telegram_photo(chat_id, image_bytes, caption="<b>Didascalia</b>")
```

---

## 8. Sicurezza del webhook

- Verifica IP: in produzione (`DEBUG != 1`) le richieste al webhook vengono accettate solo se provenienti dalle subnet ufficiali di Telegram (`149.154.160.0/20` e `91.108.4.0/22`). In development questa verifica è disabilitata.
- Secret path: il webhook usa `secrets.compare_digest` per confrontare il segreto nell'URL, prevenendo timing attack.
- CSRF exempt: l'endpoint webhook è escluso dalla protezione CSRF di Flask-WTF, perché le richieste in entrata da Telegram non hanno token.
- Collegamento solo da chat privata: `/start <token>` viene ignorato se `chat.type != 'private'`. Da un gruppo il `chat_id` salvato sarebbe quello del gruppo e ogni membro agirebbe come l'utente collegato.
- Nomi nei messaggi HTML: i messaggi del bot usano `parse_mode=HTML`. Nickname pubblico e nome camera vengono normalizzati al salvataggio (`safe_display_text`: `<`, `>`, `&` → ‹ › ＆), i testi d'errore dei servizi vengono escapati prima dell'invio.
- Self-service camere: blocco staff e flag per evento valgono anche per i comandi del bot (vedi README-STANZE.md, "Blocchi e interruttori").
- Update ripetuti: se la risposta al webhook arriva in ritardo o fallisce, Telegram rimanda lo stesso update. `_first_telegram_update` scarta un `update_id` già ricevuto (chiave Redis `tg:update:<id>`, 24 ore) rispondendo `{'status': 'duplicate'}`, così un comando non viene eseguito due volte. Con Redis non disponibile l'update viene elaborato.

---

## 9. Troubleshooting rapido

| Problema | Causa probabile | Soluzione |
|----------|----------------|-----------|
| Il bot non risponde ai comandi | Webhook non registrato o URL errato | Ri-esegui `setWebhook` e controlla `getWebhookInfo` |
| `last_error_message: 403` | IP del server non raggiungibile da Telegram | Controlla firewall/reverse proxy |
| Nessun messaggio al gruppo staff | `TELEGRAM_STAFF_GROUP_ID` vuoto o errato | Verifica l'ID con `getUpdates` |
| Token scaduto al collegamento | L'utente ha impiegato più di 10 minuti | Generare un nuovo link dal portale |
| `Unauthorized IP Origin` nei log | Richiesta non proveniente da Telegram | Normale se qualcuno tenta il webhook direttamente; ignorabile |
| Il bot invia messaggi in ambiente di sviluppo | `DEBUG=1`/`True` non disattiva l'invio Telegram (la cache è sempre Redis, indipendentemente da `DEBUG` - vedi `config.py`) | Usa un bot separato (token/gruppo staff dedicati) per l'ambiente di sviluppo |

---

## 10. Architettura del codice (v1.139.2)

`app/blueprints/telegram.py` contiene le route (collegamento, scollegamento, `/link/<token>`, webhook) e `_handle_callback_query()`. La logica dei comandi sta nel pacchetto `app/bot/`:

| File | Contenuto |
|------|-----------|
| `dispatch.py` | `process_message(message, edit_message_id=None)`: smistamento di ogni messaggio scritto o tasto toccato; `reverse_link_token()` per il collegamento dal bot |
| `context.py` | `BotContext`: messaggio, chat, testo, primo token, utente, lingue, indice dell'albero, posizione, testi; metodi `t()`, `reply()`, `menu()` |
| `registry.py` | `ACTION_REGISTRY`: azioni assegnabili alle voci del menu, con `min_permission`. Lo usano anche l'editor admin e `init-setup.py` |
| `tree.py` | Indice dell'albero, posizione e attesa in Redis, regole di visibilità, render dei menu |
| `strings.py` | Dizionario dei testi IT/EN (`build_bot_strings`) |
| `general.py` | `UNIVERSAL_COMMANDS` e `GENERAL_ACTIONS` (profilo, ordini, biglietto, location, myroom, testo fisso) |
| `rooms.py` | `ROOM_REGEX_COMMANDS` e `ROOM_ACTIONS` (ricerca stanza e gestione camera) |
| `staff.py` | `STAFF_ACTIONS` (coda e decisioni dello staff, Programma, foto Live) |

`_process_message` nel blueprint resta come alias di `dispatch.process_message`, usato da `_handle_callback_query()`.

### Ordine dello smistamento

1. `/start`: router a prefissi. Un payload con la forma di un gettone di collegamento (`LINK_TOKEN_RE`) collega l'account, solo in chat privata, e azzera attese e modalità foto; i prefissi `inv_` e `tr_` sono riservati ai lotti 4 e 5; un payload sconosciuto prosegue come `/start` semplice.
2. Utente non collegato: tasto per collegarsi o registrarsi (`bot_signup`). Nei gruppi le chat non collegate vengono ignorate, senza risposta.
3. Foto per l'Infopoint Live.
4. Comandi "fusi" con l'id in coda (`/staff_camere_cancellazione_80` diventa `/staff_camere_cancellazione 80`). Per questo l'editor del menu rifiuta le voci il cui percorso fuso coincide con un comando fisso (`RESERVED_COMMAND_NAMES` in `app/bot/registry.py`, controllato da `BotMenuService.reserved_name_clash` alla creazione, al cambio di nome anche sui discendenti e allo spostamento): una voce `qr` farebbe arrivare `/qr_12` alla voce invece che al QR. `cedi` e `lingua`/`language` restano fuori dall'elenco perché sono voci del menu fatte apposta.
5. Testo libero, in quest'ordine: descrizione della foto Live (`photo_caption`), valore per Staff › Programma (`schedule`), email corretta della registrazione, valore di un comando in attesa (`command`), istruzioni della modalità foto. Le attese vivono in un solo slot per chat (`tg_expect_<chat_id>`, `app/bot/chat_state.py`); ogni comando scritto e ogni tasto lo azzera. Il `BotContext` si costruisce dopo questo passo, con testo e primo token definitivi.
6. `UNIVERSAL_COMMANDS`: coppie `(riconoscitore(ctx), gestore(ctx, parts))` per `/ritira`, `/smetti`, `/back`, `/home`, `/lingua`, `/evento`, `/qr_<id>`, valutate prima dell'albero.
7. `ROOM_REGEX_COMMANDS`: coppie `(regex, gestore(ctx, match))` applicate a `ctx.first_token`, per i comandi delle camere con il nome variabile (`/data_in_…`, `/invita_…`, `/accetta_…`, `/conferma_cancellazione`, …).
8. Risoluzione nell'albero (percorso assoluto o nome corto relativo alla posizione), con i controlli: permesso effettivo della voce, condizione di visibilità, `min_permission` dell'azione, directory con almeno un figlio visibile.
9. Per una voce azione, il gestore registrato per `(action_group, action_key)` in `GENERAL_ACTIONS`, `ROOM_ACTIONS` o `STAFF_ACTIONS` (le chiavi non si sovrappongono).
10. Altrimenti: menu della posizione corrente o messaggio di aiuto.

Ogni gestore restituisce lo status del webhook (`'ok'`, `'forbidden'`, `'error'`, …) e `process_message` risponde `jsonify({'status': ...}), 200`. Per il comando di un tasto (`callback=True`) `process_message` ritorna la coppia (risposta, toast): il toast è la prima riga del primo errore mandato con `ctx.reply`, al massimo 200 caratteri, e il blueprint lo passa ad `answer_callback_query` solo dopo l'esecuzione.

### Aggiungere un comando o un'azione

- Nuova azione per le voci del menu: chiave in `ACTION_REGISTRY` (`registry.py`), funzione `handle_xxx(ctx, node, parts)` nel modulo del gruppo, riga nella sua tabella (`GENERAL_ACTIONS`, `ROOM_ACTIONS` o `STAFF_ACTIONS`). La voce si crea dall'editor admin o con una funzione di seed in `init-setup.py`.
- Comando senza voce nel menu, valido da qualunque posizione: coppia riconoscitore/gestore in `UNIVERSAL_COMMANDS`.
- Comando camera con un nome che contiene un valore: regex in `ROOM_REGEX_COMMANDS`. L'ordine della lista conta: vince la prima regex che corrisponde.
- Testi: chiave IT/EN in `strings.py`, letta con `ctx.t('chiave')`. Risposte con `ctx.reply(testo, righe_tasti)`; i menu con `ctx.menu(...)`, che riscrive il messaggio dopo il tocco su un tasto di menu.

### Test

`test/tg_harness.py` fa passare i messaggi dal webhook vero, senza chiamate a Telegram. Fornisce il fixture `tg_bot`, che registra messaggi inviati, messaggi riscritti, foto e risposte ai callback; gli helper `write` (messaggio scritto), `tap` (tocco su un tasto) e `post_update`; la lettura dei tasti (`buttons`, `find_button`); i costruttori `tg_user`, `staff_user` e `room_scenario`. I test lo importano con `from tg_harness import ...`.

I test del bot sono in `test/test_tg_harness.py`, `test/test_bot_generale.py`, `test/test_bot_staff.py`, `test/test_bot_camere_proprietario.py`, `test/test_bot_camere_ospite.py`, insieme ai `test_bot_*` e `test_telegram_*` già esistenti. `test/test_telegram_texts.py` confronta il dizionario dei testi con lo snapshot `test/fixtures/telegram_texts_snapshot.json`.
