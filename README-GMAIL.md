# Invio email via Gmail API (Google Workspace OAuth2)

*[Read in English](README-GMAIL_EN.md)*

ConNet Suite può inviare le email in due modi:

| Modalità | Quando usarla |
|----------|---------------|
| **SMTP classico** (default) | Qualsiasi server mail (Mailcow, Aruba, ecc.) |
| **Gmail API via OAuth2** | Account Gmail / Google Workspace |

Qui è descritta la modalità Gmail API.

---

## Perché Gmail API invece di SMTP?

Su Workspace Google non permette più l'autenticazione SMTP con la password dell'account. Le alternative sono le Password per le App, disponibili solo su Gmail personale e non su Workspace, e la Gmail API via OAuth2.

Con l'API il token si rinnova da solo in background e non scade dopo 90 giorni come le App Password.

---

## Panoramica del flusso

```
Google Cloud Console
  → Crea progetto
  → Abilita Gmail API
  → Configura OAuth consent screen
  → Crea credenziali OAuth (tipo: App Desktop)
  → Scarica credentials.json

Sul tuo PC locale (con browser)
  → Esegui lo script di autorizzazione
  → Accedi con l'account Google dell'associazione
  → Viene generato token.json

Sul server
  → Carica credentials.json e token.json in credentials/
  → Attiva Gmail API dal pannello Impostazioni admin
```

---

## Step 1: crea il progetto in Google Cloud Console

1. Vai su [https://console.cloud.google.com](https://console.cloud.google.com)
2. In alto a sinistra clicca sul selettore di progetto → **Nuovo progetto**
3. Nome suggerito: `ConNet Mail`
4. Clicca **Crea** e attendi

---

## Step 2: Abilita la Gmail API

1. Nel menu a sinistra: **API e servizi → Libreria**
2. Cerca `Gmail API`
3. Clicca sul risultato → **Abilita**

---

## Step 3: Configura la schermata di consenso OAuth

1. Menu: **API e servizi → Schermata consenso OAuth**
2. Tipo utente: **Interno** *(se hai Google Workspace; non richiede verifica)*  
   Oppure **Esterno** se usi Gmail gratuito *(in questo caso aggiungi il tuo account come utente di test)*
3. Compila i campi obbligatori:
   - Nome app: `ConNet Suite`
   - Email di supporto: il tuo indirizzo
   - Email del developer: il tuo indirizzo
4. Clicca **Salva e continua** su tutti gli step successivi

---

## Step 4: Crea le credenziali OAuth

1. Menu: **API e servizi → Credenziali**
2. Clicca **+ Crea credenziali → ID client OAuth**
3. Tipo di applicazione: **App desktop**
4. Nome: `ConNet Server`
5. Clicca **Crea**
6. Clicca **Scarica JSON** e salva il file come `credentials.json`

> **Attenzione:** il codice si aspetta esattamente `credentials.json`, non rinominare il file.

---

## Step 5: Genera token.json sul tuo PC locale

Questo passaggio va fatto sul tuo computer e non sul server, perché apre un browser.

### Prerequisiti PC locale

```bash
pip install google-api-python-client google-auth-oauthlib
```

### Script di autorizzazione

Crea un file `genera_token.py` sul tuo PC e incolla questo codice:

```python
from google_auth_oauthlib.flow import InstalledAppFlow
import json, os

SCOPES = ['https://www.googleapis.com/auth/gmail.send']

# Assicurati che credentials.json sia nella stessa cartella dello script
flow = InstalledAppFlow.from_client_secrets_file('credentials.json', SCOPES)
creds = flow.run_local_server(port=0)

# Salva il token
with open('token.json', 'w') as f:
    f.write(creds.to_json())

print("✅ token.json generato correttamente!")
print(f"   Valido fino a: {creds.expiry}")
print(f"   Refresh token presente: {'✓' if creds.refresh_token else '✗'}")
```

### Esegui lo script

```bash
python genera_token.py
```

Si apre il browser: accedi con l'account Google che invierà le email (es. `noreply@tuodominio.it`) e autorizza l'applicazione.

Al termine `token.json` si trova nella stessa cartella.

> Se il browser non si apre da solo, copia l'URL mostrato in console e incollalo a mano.

---

## Step 6: Carica i file sul server

Metti entrambi i file nella cartella `credentials/` dentro `connet-suite/`, la directory montata come `/app` nel container Docker:

```
/percorso/portale/
├── connet-suite/
│   ├── credentials/           ← QUESTA CARTELLA
│   │   ├── credentials.json   ← scaricato al Step 4
│   │   └── token.json         ← generato al Step 5
│   └── app/
└── .env
```

**Via SCP dal tuo PC:**

```bash
scp credentials.json token.json utente@tuo-server:/percorso/portale/connet-suite/credentials/
```

**Permessi raccomandati** (solo il processo web deve leggere questi file):

```bash
chmod 600 /percorso/portale/connet-suite/credentials/credentials.json
chmod 600 /percorso/portale/connet-suite/credentials/token.json
chown www-data:www-data /percorso/portale/connet-suite/credentials/
```

---

## Step 7: Attiva Gmail API nel pannello admin

1. Vai su `/admin/settings` (Impostazioni Generali)
2. Trova la sezione **Email (SMTP)**
3. Imposta `MAIL_USE_GMAIL_API` → **True**
4. Verifica che `MAIL_SENDER_NAME` e `MAIL_DEFAULT_SENDER` abbiano i valori corretti
5. Clicca **Salva Tutto**

> `MAIL_USE_GMAIL_API=True` si può impostare anche direttamente nel `.env`: il valore del `.env` fa da fallback quando manca in DB.

---

## Step 8: Configura l'alias "Invia come" in Gmail *(se necessario)*

Se `MAIL_DEFAULT_SENDER` è diverso dall'account con cui ti sei autenticato  
(es. autenticato con `tech@tuodominio.it` ma vuoi inviare da `noreply@tuodominio.it`):

1. Apri Gmail dell'account autenticato
2. **Impostazioni → Visualizza tutte le impostazioni → Account → Invia messaggio come**
3. Aggiungi `noreply@tuodominio.it` e confermalo

---

## Step 9: Test invio email

Invia un'email di test dal pannello admin (Comunicazioni → Invia Email) e controlla il log:

```bash
tail -f /percorso/portale/logs/email_debug_$(date +%Y-%m-%d).log
```

Cerca le righe `STATUS: SUCCESS SENT`: se il `MODE` riportato è `GMAIL_API`, l'invio funziona.

---

## Rinnovo automatico del token

Il `token.json` contiene un refresh token che non scade da solo: resta valido finché non revochi l'accesso da Google, quindi non va rigenerato periodicamente. ConNet lo usa per rinnovare in automatico il token di accesso a ogni invio, quando serve (circa ogni ora).

### Quando rigenerare il token?

Solo se revochi a mano l'accesso da [https://myaccount.google.com/permissions](https://myaccount.google.com/permissions), elimini il progetto Google Cloud, oppure cambi l'account Google in uso. In questi casi riparti dallo Step 5.

---

## Risoluzione problemi

| Errore | Causa | Soluzione |
|--------|-------|-----------|
| `credentials.json not found` | File mancante o percorso sbagliato | Verifica che sia in `connet-suite/credentials/` |
| `Token has been expired or revoked` | Token revocato manualmente | Ripeti Step 5 e ricarica `token.json` |
| `insufficientPermissions` | Scope Gmail API mancante | Rigenera le credenziali con lo scope `gmail.send` |
| `The service gmail has not been enabled` | API non abilitata nel progetto Cloud | Vai Step 2 e abilita la Gmail API |
| Mail inviate da account sbagliato | Autenticato con account diverso | Ripeti Step 5 accedendo con l'account corretto |

---

## Dipendenze Python richieste

`google-api-python-client` e `google-auth-oauthlib` sono in `requirements.txt`; `google-auth-httplib2` si installa come dipendenza transitiva di `google-api-python-client`:

```
google-api-python-client
google-auth-httplib2
google-auth-oauthlib
```

Se mancassero:

```bash
pip install google-api-python-client google-auth-httplib2 google-auth-oauthlib
# oppure dentro Docker:
docker exec connet_web pip install google-api-python-client google-auth-httplib2 google-auth-oauthlib
```
