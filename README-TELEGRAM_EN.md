# Telegram Integration - ConNet Suite

*[Leggi in italiano](README-TELEGRAM.md)*

Complete guide to getting the Telegram integration working: bot creation, retrieving credentials, webhook configuration, and using the message-sending features.

---

## 1. Creating the bot on Telegram

1. Open Telegram and search for **@BotFather**.
2. Send the command `/newbot`.
3. Follow the instructions: choose a **name** (e.g. `ConNet Bot`) and a **username** (must end in `bot`, e.g. `connet_bot`).
4. BotFather replies with the bot's **token**, in the format:

   ```
   123456789:*****************************
   ```

   Copy this token, you'll need it shortly.

5. (Optional but recommended) Set the bot's avatar and description:
   - `/setuserpic` - upload a profile picture
   - `/setdescription` - text shown to users before starting the bot
   - `/setcommands` - register the commands visible in the bot's keyboard (see section 6)

---

## 2. Getting the Staff group ID

The portal sends automatic alerts (500 errors, completed broadcasts, etc.) to a Telegram group reserved for staff.

1. Create a Telegram group (or use an existing one) and add the bot as **administrator**.
2. Send any message in the group.
3. Open in your browser:

   ```
   https://api.telegram.org/bot<TOKEN>/getUpdates
   ```

   Replace `<TOKEN>` with the token obtained in step 1.

4. In the JSON response, look for the `"chat"` field with `"type": "group"` or `"supergroup"`. The ID is the value of `"id"`, typically a negative number like `-1001234567890`.

> **Note:** if `getUpdates` returns an empty array, make sure you sent at least one message in the group after adding the bot.

---

## 3. Configuring the webhook

The webhook allows Telegram to send the portal the messages that users write to the bot (commands `/profilo`, `/biglietto`, etc.).

### 3.1 - Webhook URL

The portal exposes the endpoint:

```
https://<your-domain>/telegram/webhook/<TELEGRAM_WEBHOOK_SECRET>
```

`TELEGRAM_WEBHOOK_SECRET` is generated automatically by `init-setup.py` on first run. You can retrieve it from the Admin panel → Settings → `TELEGRAM_WEBHOOK_SECRET`.

### 3.2 - Registering the webhook with Telegram

Call the Telegram API from your browser or with `curl`:

```bash
curl "https://api.telegram.org/bot<TOKEN>/setWebhook" \
  --data "url=https://<your-domain>/telegram/webhook/<SECRET>" \
  --data "allowed_updates=[\"message\"]" \
  --data "drop_pending_updates=true"
```

Expected response:

```json
{"ok": true, "result": true, "description": "Webhook was set"}
```

### 3.3 - Checking webhook status

```bash
curl "https://api.telegram.org/bot<TOKEN>/getWebhookInfo"
```

Relevant fields in the response:
- `url` - must match the URL that was set
- `has_custom_certificate` - `false` if you're using a standard certificate (Let's Encrypt)
- `last_error_message` - if present, indicates a problem (e.g. domain unreachable)
- `pending_update_count` - how many updates are queued (should be 0 in steady state)

### 3.4 - Removing the webhook (only if necessary)

```bash
curl "https://api.telegram.org/bot<TOKEN>/deleteWebhook"
```

---

## 4. Configuring settings in the Admin panel

Go to **Admin → System Settings** and fill in the following values:

| Key                         | Value                                                           |
|----------------------------|----------------------------------------------------------------|
| `TELEGRAM_BOT_TOKEN`       | Token obtained from BotFather (e.g. `123456:*********`)         |
| `TELEGRAM_BOT_USERNAME`    | Bot username **without `@`** (e.g. `connet_bot`)                |
| `TELEGRAM_STAFF_GROUP_ID`  | Staff group ID (e.g. `-1001234567890`)                          |
| `TELEGRAM_WEBHOOK_SECRET`  | Generated automatically - do not change without updating the webhook |

---

## 5. How the user account linking works

1. The user clicks **"Link Telegram"** in the portal's preferences (or from the homepage banner).
2. The portal generates a single-use token (32 characters, TTL 10 minutes) stored in Redis under the key `tg_link_<token>`.
3. The user is redirected to `https://t.me/<bot_username>?start=<token>`.
4. The bot receives the `/start <token>` command via webhook.
5. The portal verifies the token in Redis, saves the Telegram `chat_id` on the user, and deletes the token.
6. Active safeguards:
   - A Telegram `chat_id` can be linked to only one ConNet account.
   - The token expires after 10 minutes.
   - The rate-limiter blocks more than 3 requests/minute per user.

To **unlink** the bot: Admin → user profile → unlink, or directly from the user's own preferences. The portal deletes the link in the DB first, then sends the unlink confirmation to the chat_id saved beforehand.

---

## 6. Commands available in the bot

Register them with BotFather via `/setcommands` to show them in the keyboard:

```
profilo - Membership status and dues
ordini - Summary of recent purchases
biglietto - Entry pass QR code
stanza - Hotel booking submenu (details and management)
location - Event address and Google Maps link
lingua_it - Set the bot language to Italian
language_en - Set bot language to English
help - Show all available commands
```

The bot supports both languages (`it`/`en`). The language is saved in the user profile and is synchronized with the portal's preferences.

---

## 6bis. Room self-service commands

Besides the static commands above, the bot exposes a dynamic navigation tree (`BotMenuNode`/`BotMenuService`, managed via Admin → Telegram Bot → Menu) with a branch dedicated to room management. They are not to be registered with BotFather: they appear and disappear at runtime depending on the user's state, and are documented here only for those working on the code.

Every node in the bot's navigation tree carries both an Italian and an English name (`BotMenuNode.name_it`/`name_en`), and command resolution accepts either one regardless of the bot's configured language: every base command below therefore also works under its English form (`/search`, `/available_rooms`, `/respond_invite`, `/respond_request`, `/respond_transfer`, `/invite`, `/transfer`, `/cancel_room`, `/leave`, `/remove`, `/room_name`, `/join_mode`, `/hide_from_list`, `/hide_dates`, `/show_dates`, `/show_rooms_type`, `/room_notifications`, `/room`, `/manage`). The exception is the dynamic ID-suffixed shortcuts generated inline in the lists below (`/invita_<id>`, `/richiedi_<id>`, `/accetta_*`, `/rifiuta_*`, `/conferma_*`, etc.): these are hardcoded in Italian in the bot's source and get emitted as-is even to English-speaking users - documented below exactly as they appear in a real chat.

**Search and invites** (`/stanza/cerca` / `/room/search`, always reachable from `/stanza`/`/room`):

| Command | Visible when | What it does |
|---|---|---|
| `/cerca` / `/search` | you own a room | Lists users without a room (Name, Fursuiter, `/invita_<id_member>`) |
| `/camere_libere` / `/available_rooms` | you neither have nor own a room | Lists public rooms with free spots (`/richiedi_<id_camera>`) |
| `/rispondi_invito` / `/respond_invite` | you have at least one pending received invite | Lists received invites (`/accetta_invito_<id>` / `/rifiuta_invito_<id>`) |
| `/rispondi_richiesta` / `/respond_request` | you are the owner and have pending join requests | Lists received requests (`/accetta_<memberid>` / `/rifiuta_<memberid>`) |
| `/rispondi_trasferimento` / `/respond_transfer` | you have a pending received transfer proposal | Lists the proposal(s) (`/accetta_trasferimento_<id>` / `/rifiuta_trasferimento_<id>`) |

**Managing your own room** (`/stanza/gestione` / `/room/manage`, visible only if you have an active room - a guest sees only `/uscita`/`/leave`):

| Command | Role required | What it does |
|---|---|---|
| `/invita <id_member>` / `/invite <id_member>` | owner | Invites a user (same effect as `/invita_<id_member>` generated by `/cerca`) |
| `/trasferimento` / `/transfer` | owner, if not blocked by staff | With no arguments, first lists the room's members, then users without a room (`/trasferimento_<memberid>`) |
| `/cancellazione` / `/cancel_room` → `/conferma_cancellazione` | owner, if not blocked by staff | Requires explicit confirmation before cancelling the room |
| `/uscita` / `/leave` → `/conferma_uscita` | guest (not owner) | Requires explicit confirmation before leaving the room |
| `/espelli` / `/remove` | owner, if there are guests | Lists active guests (`/espelli_<memberid>`) |
| `/nome_camera <testo>` / `/room_name <text>` | owner | Sets the room's custom name |
| `/modalita_adesione`/`/join_mode`, `/nascondi_lista`/`/hide_from_list`, `/nascondi_date`/`/hide_dates` | owner | Room settings (join mode, visibility in public list, date visibility) |
| `/date_disponibili`/`/show_dates`, `/elenco_camere`/`/show_rooms_type` | owner | Show respectively the dates and the types available for a change |
| `/notifiche_camera` / `/room_notifications` | there is at least one pending received notification (invite, request, or transfer) | Grouped summary with the command to satisfy each one |
| `/ritira <id>` | owner/guest, depending on the type | Withdraws a request/invite/proposal that YOU sent, before the other party responds - this specific one is registered as a universal shortcut reachable from anywhere, but **only in its Italian form**; the English tree name `/withdraw` also resolves, but (like every other command in this table) only when reachable from the current menu position or used as a full absolute path |

Implementation notes:
- The commands `/accetta_*`, `/rifiuta_*`, `/invita_<id>`, `/richiedi_<id>`, `/trasferimento_<memberid>`, `/espelli_<memberid>`, `/conferma_*` are dynamic shortcuts generated inline in the lists above: they call the same domain logic as the corresponding manual syntax (`<comando> <id> [rifiuta|reject]`, default = approve), which remains available regardless. Unlike the base commands, though, these shortcuts are matched by a hardcoded Italian-only regex in the bot's source and are never translated.
- `trasferimento`/`cancellazione` (and generally every `gestione` action) respect the `EventRoom.self_service_locked` lock set by staff on a single room; `trasferimento`/`cancellazione`/`date_change`/`type_change` also have a dedicated `EventRoomSettings.*_enabled_for_users` flag that disables them for the whole event.
- The name shown in the lists is a clickable link to the public showcase (`shop.public_user_profile`) only if the user has an approved profile visible in the public list; otherwise it stays plain text.

---

## 7. Sending messages from the portal

### Single message (synchronous)

```python
from app.telegram_service import send_telegram_message

send_telegram_message(chat_id, "<b>Testo HTML</b>", parse_mode='HTML')
```

### Staff alert (group)

```python
from app.telegram_service import send_staff_alert

send_staff_alert("Messaggio urgente per lo staff")
```

The header `🚨 SISTEMA CONNET 🚨` is automatically prepended.

### Admin-only alert (private DM, not the Staff group)

```python
from app.telegram_service import notify_admins_telegram_alert

notify_admins_telegram_alert("Alert text")
```

Unlike `send_staff_alert` (Staff group, visible to everyone), this function sends a **1:1 DM** to every user with a linked `telegram_chat_id` **and** the `admin.all` permission. It's for sensitive operations that shouldn't be visible to the whole staff (today: GDPR anonymization, see `README-GDPR_EN.md`); the prepended header is `🔒 GDPR`.

### Mass broadcast (asynchronous)

```python
from app.telegram_service import send_mass_telegram

chat_ids = [123456, 789012, ...]  # lista di chat_id
send_mass_telegram(chat_ids, "<b>Annuncio a tutti</b>")
```

Runs in a separate thread with rate-limiting at 20 msg/sec (Telegram limit: 30/sec). On completion it automatically sends a report to the staff group.

### Photo/QR Code

```python
from app.telegram_service import send_telegram_photo

send_telegram_photo(chat_id, image_bytes, caption="<b>Didascalia</b>")
```

---

## 8. Webhook security

- **IP verification**: in production (`DEBUG != 1`) webhook requests are accepted only if they come from Telegram's official subnets (`149.154.160.0/20` and `91.108.4.0/22`). In development this check is disabled.
- **Secret path**: the webhook uses `secrets.compare_digest` to compare the secret in the URL, preventing timing attacks.
- **CSRF exempt**: the webhook endpoint is explicitly excluded from Flask-WTF's CSRF protection (necessary for incoming requests from Telegram).

---

## 9. Quick troubleshooting

| Problem | Likely cause | Solution |
|----------|----------------|-----------|
| The bot doesn't respond to commands | Webhook not registered or wrong URL | Re-run `setWebhook` and check `getWebhookInfo` |
| `last_error_message: 403` | Server IP unreachable from Telegram | Check firewall/reverse proxy |
| No message reaches the staff group | `TELEGRAM_STAFF_GROUP_ID` empty or wrong | Verify the ID with `getUpdates` |
| Token expired at linking | The user took more than 10 minutes | Generate a new link from the portal |
| `Unauthorized IP Origin` in logs | Request not coming from Telegram | Normal if someone tries to hit the webhook directly; can be ignored |
| The bot sends messages in debug | `DEBUG=1` disables Redis but not Telegram | Use a separate bot for the development environment |
