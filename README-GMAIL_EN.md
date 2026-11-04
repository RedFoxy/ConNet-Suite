# Sending email via Gmail API (Google Workspace OAuth2)

*[Leggi in italiano](README-GMAIL.md)*

ConNet Suite can send email in two ways:

| Mode | When to use it |
|----------|---------------|
| **Classic SMTP** (default) | Any mail server (Mailcow, Aruba, etc.) |
| **Gmail API via OAuth2** | Gmail / Google Workspace account |

This page describes the Gmail API mode.

---

## Why Gmail API instead of SMTP?

On Workspace, Google no longer allows SMTP authentication with the account password. The alternatives are App Passwords, available only on personal Gmail and not on Workspace, and the Gmail API via OAuth2.

With the API the token renews itself in the background and does not expire after 90 days like App Passwords.

---

## Flow overview

```
Google Cloud Console
  → Create project
  → Enable Gmail API
  → Configure OAuth consent screen
  → Create OAuth credentials (type: Desktop app)
  → Download credentials.json

On your local PC (with a browser)
  → Run the authorization script
  → Sign in with the association's Google account
  → token.json is generated

On the server
  → Upload credentials.json and token.json to credentials/
  → Enable Gmail API from the admin Settings panel
```

---

## Step 1: create the project in Google Cloud Console

1. Go to [https://console.cloud.google.com](https://console.cloud.google.com)
2. Click the project selector at the top left → **New project**
3. Suggested name: `ConNet Mail`
4. Click **Create** and wait

---

## Step 2: Enable the Gmail API

1. Left menu: **APIs & Services → Library**
2. Search for `Gmail API`
3. Click the result → **Enable**

---

## Step 3: Configure the OAuth consent screen

1. Menu: **APIs & Services → OAuth consent screen**
2. User type: **Internal** *(if you have Google Workspace; no verification required)*  
   Or **External** if you use free Gmail *(in this case add your account as a test user)*
3. Fill in the required fields:
   - App name: `ConNet Suite`
   - Support email: your address
   - Developer contact email: your address
4. Click **Save and continue** on all following steps

---

## Step 4: Create the OAuth credentials

1. Menu: **APIs & Services → Credentials**
2. Click **+ Create credentials → OAuth client ID**
3. Application type: **Desktop app**
4. Name: `ConNet Server`
5. Click **Create**
6. Click **Download JSON** and save the file as `credentials.json`

> **Warning:** the code expects exactly `credentials.json`, do not rename the file.

---

## Step 5: Generate token.json on your local PC

This step must be done on your computer and not on the server, because it opens a browser.

### Local PC prerequisites

```bash
pip install google-api-python-client google-auth-oauthlib
```

### Authorization script

Create a file `genera_token.py` on your PC and paste this code:

```python
from google_auth_oauthlib.flow import InstalledAppFlow
import json, os

SCOPES = ['https://www.googleapis.com/auth/gmail.send']

# Make sure credentials.json is in the same folder as the script
flow = InstalledAppFlow.from_client_secrets_file('credentials.json', SCOPES)
creds = flow.run_local_server(port=0)

# Save the token
with open('token.json', 'w') as f:
    f.write(creds.to_json())

print("✅ token.json generated successfully!")
print(f"   Valido fino a: {creds.expiry}")
print(f"   Refresh token presente: {'✓' if creds.refresh_token else '✗'}")
```

### Run the script

```bash
python genera_token.py
```

The browser opens: sign in with the Google account that will send the emails (e.g. `noreply@tuodominio.it`) and authorize the application.

When it finishes, `token.json` is in the same folder.

> If the browser does not open on its own, copy the URL shown in the console and paste it manually.

---

## Step 6: Upload the files to the server

Put both files in the `credentials/` folder inside `connet-suite/`, the directory mounted as `/app` in the Docker container:

```
/percorso/portale/
├── connet-suite/
│   ├── credentials/           ← THIS FOLDER
│   │   ├── credentials.json   ← downloaded in Step 4
│   │   └── token.json         ← generated in Step 5
│   └── app/
└── .env
```

**Via SCP from your PC:**

```bash
scp credentials.json token.json utente@tuo-server:/percorso/portale/connet-suite/credentials/
```

**Recommended permissions** (only the web process should read these files):

```bash
chmod 600 /percorso/portale/connet-suite/credentials/credentials.json
chmod 600 /percorso/portale/connet-suite/credentials/token.json
chown www-data:www-data /percorso/portale/connet-suite/credentials/
```

---

## Step 7: Enable Gmail API in the admin panel

1. Go to `/admin/settings` (General Settings)
2. Find the **Email (SMTP)** section
3. Set `MAIL_USE_GMAIL_API` → **True**
4. Verify that `MAIL_SENDER_NAME` and `MAIL_DEFAULT_SENDER` have the correct values
5. Click **Save All**

> `MAIL_USE_GMAIL_API=True` can also be set directly in `.env`: the `.env` value is the fallback when the DB has none.

---

## Step 8: Configure the "Send as" alias in Gmail *(if needed)*

If `MAIL_DEFAULT_SENDER` is different from the account you authenticated with  
(e.g. authenticated with `tech@tuodominio.it` but you want to send from `noreply@tuodominio.it`):

1. Open Gmail for the authenticated account
2. **Settings → See all settings → Accounts → Send mail as**
3. Add `noreply@tuodominio.it` and confirm it

---

## Step 9: Test sending email

Send a test email from the admin panel (Communications → Send Email) and check the log:

```bash
tail -f /percorso/portale/logs/email_debug_$(date +%Y-%m-%d).log
```

Look for the lines `STATUS: SUCCESS SENT`: if the reported `MODE` is `GMAIL_API`, sending works.

---

## Automatic token renewal

The `token.json` file holds a refresh token that doesn't expire on its own: it stays valid until you revoke access from Google, so it does not need periodic regeneration. ConNet uses it to renew the access token automatically on every send, whenever needed (roughly every hour).

### When to regenerate the token?

Only if you manually revoke access from [https://myaccount.google.com/permissions](https://myaccount.google.com/permissions), delete the Google Cloud project, or change the Google account in use. In these cases, start again from Step 5.

---

## Troubleshooting

| Error | Cause | Solution |
|--------|-------|-----------|
| `credentials.json not found` | Missing file or wrong path | Verify it is in `connet-suite/credentials/` |
| `Token has been expired or revoked` | Token manually revoked | Repeat Step 5 and upload `token.json` again |
| `insufficientPermissions` | Missing Gmail API scope | Regenerate credentials with the `gmail.send` scope |
| `The service gmail has not been enabled` | API not enabled in the Cloud project | Go to Step 2 and enable the Gmail API |
| Emails sent from the wrong account | Authenticated with a different account | Repeat Step 5 signing in with the correct account |

---

## Required Python dependencies

`google-api-python-client` and `google-auth-oauthlib` are in `requirements.txt`; `google-auth-httplib2` is installed as a transitive dependency of `google-api-python-client`:

```
google-api-python-client
google-auth-httplib2
google-auth-oauthlib
```

If they are missing:

```bash
pip install google-api-python-client google-auth-httplib2 google-auth-oauthlib
# oppure dentro Docker:
docker exec connet_web pip install google-api-python-client google-auth-httplib2 google-auth-oauthlib
```
