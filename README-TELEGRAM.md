# Integrazione Telegram - ConNet Suite

*[Read in English](README-TELEGRAM_EN.md)*

Guida completa per attivare l'integrazione Telegram: creazione del bot, recupero delle credenziali, configurazione del webhook e uso delle funzioni di invio messaggi.

---

## 1. Creare il bot su Telegram

1. Apri Telegram e cerca **@BotFather**.
2. Invia il comando `/newbot`.
3. Segui le istruzioni: scegli un **nome** (es. `ConNet Bot`) e uno **username** (deve finire in `bot`, es. `connet_bot`).
4. BotFather risponde con il **token** del bot, nel formato:

   ```
   123456789:*****************************
   ```

   Copia questo token, ti servirà tra poco.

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

### 3.2 - Registrare il webhook su Telegram

Chiama l'API di Telegram dal browser o con `curl`:

```bash
curl "https://api.telegram.org/bot<TOKEN>/setWebhook" \
  --data "url=https://<tuo-dominio>/telegram/webhook/<SECRET>" \
  --data "allowed_updates=[\"message\"]" \
  --data "drop_pending_updates=true"
```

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
3. L'utente viene reindirizzato su `https://t.me/<bot_username>?start=<token>`.
4. Il bot riceve il comando `/start <token>` via webhook.
5. Il portale verifica il token in Redis, salva il `chat_id` Telegram sull'utente e cancella il token.
6. Sicurezze attive:
   - Un `chat_id` Telegram può essere collegato a un solo account ConNet.
   - Il token scade dopo 10 minuti.
   - Il rate-limiter blocca più di 3 richieste/minuto per utente.

Per **scollegare** il bot: Admin → profilo utente → scollega, oppure direttamente l'utente dalle preferenze. Il portale cancella prima il collegamento nel DB, poi manda la conferma di scollegamento al chat_id salvato in precedenza.

---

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

---

## 6bis. Comandi di autogestione camere (self-service)

Oltre ai comandi statici visti sopra, il bot espone un albero di navigazione dinamico (`BotMenuNode`/`BotMenuService`, gestito da Admin → Bot Telegram → Menu) con un ramo dedicato alla gestione delle stanze. Non vanno registrati su BotFather: compaiono e spariscono a runtime a seconda dello stato dell'utente, e sono documentati qui solo per chi lavora sul codice.

**Ricerca e inviti** (`/stanza/cerca`, sempre raggiungibile da `/stanza`):

| Comando | Visibile quando | Cosa fa |
|---|---|---|
| `/cerca` | sei proprietario di una camera | Elenca gli utenti senza camera (Nome, Fursuiter, `/invita_<id_member>`) |
| `/camere_libere` | non hai né possiedi una camera | Elenca le camere pubbliche con posti liberi (`/richiedi_<id_camera>`) |
| `/rispondi_invito` | hai almeno un invito ricevuto in sospeso | Elenca gli inviti ricevuti (`/accetta_invito_<id>` / `/rifiuta_invito_<id>`) |
| `/rispondi_richiesta` | sei proprietario e hai richieste di adesione in sospeso | Elenca le richieste ricevute (`/accetta_<memberid>` / `/rifiuta_<memberid>`) |
| `/rispondi_trasferimento` | hai una proposta di trasferimento ricevuta in sospeso | Elenca la/le proposte (`/accetta_trasferimento_<id>` / `/rifiuta_trasferimento_<id>`) |

**Gestione della propria camera** (`/stanza/gestione`, visibile solo se hai una camera attiva - un ospite vede solo `/uscita`):

| Comando | Ruolo richiesto | Cosa fa |
|---|---|---|
| `/invita <id_member>` | proprietario | Invita un utente (stesso effetto di `/invita_<id_member>` generato da `/cerca`) |
| `/trasferimento` | proprietario, se non bloccato dallo staff | Senza argomenti elenca prima i membri della camera poi gli utenti senza camera (`/trasferimento_<memberid>`) |
| `/cancellazione` → `/conferma_cancellazione` | proprietario, se non bloccato dallo staff | Richiede conferma esplicita prima di cancellare la camera |
| `/uscita` → `/conferma_uscita` | ospite (non proprietario) | Richiede conferma esplicita prima di lasciare la camera |
| `/espelli` | proprietario, se ci sono ospiti | Elenca gli ospiti attivi (`/espelli_<memberid>`) |
| `/nome_camera <testo>` | proprietario | Imposta il nome personalizzato della camera |
| `/modalita_adesione`, `/nascondi_lista`, `/nascondi_date` | proprietario | Impostazioni della camera (join mode, visibilità in lista pubblica, visibilità date) |
| `/date_disponibili`, `/elenco_camere` | proprietario | Mostrano rispettivamente le date e le tipologie disponibili per un cambio |
| `/notifiche_camera` | c'è almeno una notifica ricevuta in sospeso (invito, richiesta o trasferimento) | Riepilogo raggruppato con il comando per soddisfare ciascuna |
| `/ritira <id>` | proprietario/ospite, a seconda del tipo | Ritira una richiesta/invito/proposta che TU hai inviato, prima che l'altra parte risponda |

Note d'implementazione:
- I comandi `/accetta_*`, `/rifiuta_*`, `/invita_<id>`, `/richiedi_<id>`, `/trasferimento_<memberid>`, `/espelli_<memberid>`, `/conferma_*` sono scorciatoie dinamiche generate inline negli elenchi sopra: richiamano la stessa logica di dominio della sintassi manuale corrispondente (`<comando> <id> [accetta|rifiuta]`), che resta comunque sempre disponibile.
- `trasferimento`/`cancellazione` (e in generale ogni azione di `gestione`) rispettano il blocco `EventRoom.self_service_locked` impostato dallo staff su una singola camera; `trasferimento`/`cancellazione`/`date_change`/`type_change` hanno anche un flag dedicato `EventRoomSettings.*_enabled_for_users` che li disabilita per l'intero evento.
- Il nome mostrato negli elenchi è un link cliccabile alla vetrina pubblica (`shop.public_user_profile`) solo se l'utente ha un profilo approvato e visibile in lista pubblica; altrimenti resta testo semplice.

---

## 7. Invio messaggi dal portale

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

Viene automaticamente anteposta l'intestazione `🚨 SISTEMA CONNET 🚨`.

### Allerta ai soli admin (DM privato, non il gruppo Staff)

```python
from app.telegram_service import notify_admins_telegram_alert

notify_admins_telegram_alert("Testo dell'alert")
```

A differenza di `send_staff_alert` (gruppo Staff, visibile a tutti), questa funzione manda un **DM 1:1** a ogni utente con `telegram_chat_id` collegato **e** permesso `admin.all`. Serve per operazioni sensibili che non devono finire sotto gli occhi di tutto lo staff (oggi: l'anonimizzazione GDPR, vedi `README-GDPR.md`); l'intestazione anteposta è `🔒 GDPR`.

### Broadcast massivo (asincrono)

```python
from app.telegram_service import send_mass_telegram

chat_ids = [123456, 789012, ...]  # lista di chat_id
send_mass_telegram(chat_ids, "<b>Annuncio a tutti</b>")
```

Viene eseguito in un thread separato con rate-limiting a 20 msg/sec (limite Telegram: 30/sec). Al termine invia automaticamente un report al gruppo staff.

### Foto/QR Code

```python
from app.telegram_service import send_telegram_photo

send_telegram_photo(chat_id, image_bytes, caption="<b>Didascalia</b>")
```

---

## 8. Sicurezza del webhook

- **Verifica IP**: in produzione (`DEBUG != 1`) le richieste al webhook vengono accettate solo se provenienti dalle subnet ufficiali di Telegram (`149.154.160.0/20` e `91.108.4.0/22`). In development questa verifica è disabilitata.
- **Secret path**: il webhook usa `secrets.compare_digest` per confrontare il segreto nell'URL, prevenendo timing attack.
- **CSRF exempt**: l'endpoint webhook è esplicitamente escluso dalla protezione CSRF di Flask-WTF (necessario per le richieste in entrata da Telegram).

---

## 9. Troubleshooting rapido

| Problema | Causa probabile | Soluzione |
|----------|----------------|-----------|
| Il bot non risponde ai comandi | Webhook non registrato o URL errato | Ri-esegui `setWebhook` e controlla `getWebhookInfo` |
| `last_error_message: 403` | IP del server non raggiungibile da Telegram | Controlla firewall/reverse proxy |
| Nessun messaggio al gruppo staff | `TELEGRAM_STAFF_GROUP_ID` vuoto o errato | Verifica l'ID con `getUpdates` |
| Token scaduto al collegamento | L'utente ha impiegato più di 10 minuti | Generare un nuovo link dal portale |
| `Unauthorized IP Origin` nei log | Richiesta non proveniente da Telegram | Normale se qualcuno tenta il webhook direttamente; ignorabile |
| Il bot invia messaggi in debug | `DEBUG=1` disabilita Redis ma non Telegram | Usa un bot separato per l'ambiente di sviluppo |
