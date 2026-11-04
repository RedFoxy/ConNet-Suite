# Telegram integration - ConNet Suite

*[Leggi in italiano](README-TELEGRAM.md)*

Setting up the Telegram integration: bot creation, credentials, webhook configuration and the message-sending functions.

---

## 1. Creating the bot on Telegram

1. Open Telegram and search for **@BotFather**.
2. Send the command `/newbot`.
3. Follow the instructions: choose a **name** (e.g. `ConNet Bot`) and a **username** (must end in `bot`, e.g. `connet_bot`).
4. BotFather replies with the bot's **token**, in the format:

   ```
   123456789:*****************************
   ```

   Copy the token; the next steps use it.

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

The webhook (`telegram_webhook`) is CSRF-exempt (`@csrf.exempt` directly on the view): Telegram POSTs without a token. If the bot answers no command and the logs show `POST /telegram/webhook/... 400`, the exemption is no longer on the view (1.69.3 regression, fixed in 1.69.5).

### 3.2 - Registering the webhook with Telegram

Call the Telegram API from your browser or with `curl`:

```bash
curl "https://api.telegram.org/bot<TOKEN>/setWebhook" \
  --data "url=https://<your-domain>/telegram/webhook/<SECRET>" \
  --data "allowed_updates=[\"message\",\"callback_query\",\"inline_query\"]" \
  --data "drop_pending_updates=true"
```

Without `callback_query` in `allowed_updates` Telegram does not deliver taps on inline buttons (the button flashes and nothing happens); without `inline_query` the invite from the chat picker does not work (see "Review batch 4"). The **Register webhook** button in Communications › Telegram registers the URL of the running site (`BASE_URL`) with all the types (`register_telegram_webhook()` in `app/telegram_service.py`): after a domain change press it again, Telegram keeps the old address and does not follow redirects.

**Webhook status** (Communications › Telegram, with `admin.settings`): every time it opens the page reads `getWebhookInfo` and shows the registered domain (red if different from `BASE_URL`), the update types received (red if `callback_query` or `inline_query` is missing), the inline mode read from `getMe` (`supports_inline_queries`; red when off, turned on in BotFather with `/setinline`; the row is hidden if `getMe` does not answer), queued messages and the last error. Telegram does not show the queue contents while the webhook is active, only the count. Register webhook always uses the `BASE_URL` of the running site; the "Discard queued messages" box sends `drop_pending_updates` instead of delivering them.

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
3. The user sees the `telegram/connect.html` page with the "Open Telegram" button (`https://t.me/<bot_username>?start=<token>`) and, as a fallback, the `/start <token>` command to copy and send to the bot manually: with the chat already open some clients (Telegram Desktop/Web) open the chat without sending the code (v1.84.0).
4. The bot receives the `/start <token>` command via webhook.
5. The portal verifies the token in Redis, saves the Telegram `chat_id` on the user, and deletes the token.
6. Active safeguards:
   - A Telegram `chat_id` can be linked to only one ConNet account.
   - The token expires after 10 minutes.
   - The rate-limiter blocks more than 3 requests/minute per user.

### Linking started from the bot (v1.91.0)

Anyone writing to the bot without being linked (including with an expired `/start <token>`) gets the **🔗 Link my account** button, which opens `<BASE_URL>/telegram/link/<token>`:

1. The token (`tg_rlink_<token>` in Redis, 10 minutes, single use) carries the chat's `chat_id`, name and @username; further messages from the same chat get the same token while it is valid (`tg_rlink_chat_<chat_id>`). Private chats only, never groups.
2. The page requires login (`login_required`, then back there) and shows **which Telegram account** is being linked, with name and @username, asking for confirmation with a POST (CSRF). The GET links nothing.
3. On confirmation the token is consumed, the `chat_id` is saved on the profile, the bot sends the welcome with the button menu, a security email is sent (always, as for 2FA) and a `telegram.link_from_bot` entry goes to the Activity log. If the profile had another Telegram, that one gets the unlink notice.
4. Refusals: expired or used token (410), chat already linked to another profile (409, unlink it there first).

**Language** (v1.92.2): the token also carries the Telegram app language (Italian, or English for any other, same rule as the bot replies). A visitor not yet logged in who opens the link sees the login page in that language (the route sets `session['language']` before redirecting, instead of `@login_required`); the confirmation page is shown in the Telegram language even if the profile has another one.

The explicit confirmation protects against someone sending their own link to another user: without it, opening the link would attach the generator's Telegram to the victim's profile. Route `telegram.link_from_bot`, template `telegram/link_from_bot.html`, tests in `test/test_telegram_link_from_bot.py`.

### Sign-up from the bot (v1.92.0)

The message for unlinked users has two buttons: **🔗 I already have an account: link it** (site linking, above) and **🆕 I don't have an account: create it**. The second starts the sign-up in chat (`app/services/bot_signup.py`, `rg:` callbacks):

1. **Username**: the bot offers the Telegram one with a button (only if valid and free) or it can be typed; same rules as the site (`is_valid_username`), case-insensitive check.
2. **Email**: typed; if it already has an account the bot says so and offers site linking.
3. **Summary** with Create account / Start over / Cancel.
4. On confirmation the account is created **already linked** to the chat: draft profile, Telegram client language (it/en), **no password**, unverified email. The "Verify email and set password" email is sent (`send_bot_created_user_email`, template `email/bot_user_created.html`), using the same link as admin-created accounts (`auth.activate_new_account`, 24 hours, then automatic login). The password never goes through the chat. The rest of the profile (personal data, consents) is completed on the site as after any registration.

The welcome includes the button menu, **📧 Resend activation email** (at most 3 times an hour) and **✏️ Fix email** (v1.92.1): until the account is activated (unverified email and no password) the correct email is typed in chat, the account is updated, the link sent to the old address stops working (new `security_stamp`) and a new one is sent; `telegram.signup_email_fix` entry in the Activity log, at most 3 fixes an hour. Once the account is active the email can only be changed on the site. Limits: sign-up state 15 minutes (`tg_reg_<chat_id>`), at most 2 accounts created from the same chat in 24 hours, private chats only, no sign-up while the system is locked (`is_system_locked`). Tests in `test/test_bot_signup.py`.

To **unlink** the bot: Admin → user profile → unlink, or directly from the user's own preferences. The portal deletes the link in the DB first, then sends the unlink confirmation to the chat_id saved beforehand.

---

### Staff-guided linking (v1.113.0)

**Telegram** tab in the admin user detail (`admin.user_detail_telegram`, permission `user.manage`):

- status: linked yes/no, username declared in the membership form, Telegram notifications on/off, bot, date of the last popup reset;
- **Send invitation by email** (same `email/telegram_invite.html` email as the Communications tab, helper `_send_telegram_invite`);
- **Generate link**: token `tg_link_<token>` → user id (the same one used when linking from the website, single use: the bot deletes it on the first `/start`), valid 24 hours (`TELEGRAM_STAFF_LINK_TTL`); the user's active link is kept in `tg_staff_link_<user_id>`. The page shows the direct link `https://t.me/<bot>?start=<token>`, a QR code, the `/start <token>` command and a ready-to-copy message in the user's language. Generating again cancels the previous link; "Cancel link" invalidates it;
- **Show the Telegram popup again**: sets `User.telegram_popup_reset_at`; `base.html` passes it in the `wo-base-data` JSON (`onboarding.telegramResetStamp`) and `static/js/base/onboarding.js` compares it with `localStorage.wildout_tg_reset_seen` and, if different, clears "don't show again" (`wildout_hide_tg_forever`) and the session snooze. Same mechanism for the public profile popup (`User.profile_popup_reset_at`, button at the bottom of the **Vetrina** tab, `wildout_prf_*` keys).

Actions are recorded in the activity log (`user.telegram.link_generated`, `link_revoked`, `invite_sent`, `popup_reset`, `user.public.popup_reset`).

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

`ordini` and `biglietto` only show paid orders for **future or ongoing** events (`Event.end_date >= now`, same filter on both since 2026-09-22). A paid order for an event that has already ended does not appear in either command, even if it was never cancelled.

### Inline buttons across the bot (v1.89.0)

Every bot menu and list has **inline buttons** instead of commands to tap in the text. Typed commands (`/profile`, `/invite 12345678`, `/staff_rooms_transfer_80 reject`, …) still work.

- Menus: the text lists icon, name and description of each entry, the buttons open them. Tapping a folder, Back or Home **rewrites the same message**; an action replies with a new message. Buttons carry the entry's absolute command (e.g. `/room_manage_remove`), so they keep working after the menu position (10 minutes in Redis) has expired.
- Lists: received invitations, requests and transfers (Accept / Reject), users to invite, free rooms, guests to remove, transfer recipients, check-in/check-out dates (two messages), available room types, requests to withdraw, language (🇮🇹 / 🇬🇧).
- Confirmation: sensitive actions first ask for confirmation with a Confirm / Cancel message (the buttons disappear after the choice): rejections, removal, transfer, date and room type changes, withdrawing a request, cancelling or leaving the room, staff decisions.
- Value typed after a button: `/room_name` without a name asks for it in the next message, without repeating the command (10-minute wait, single slot `tg_expect_<chat_id>` in Redis, type `command`; any command or button cancels it).
- Staff: `/list_queue` and the `transfer`/`cancel_room`/`date_change`/`change_room_type` actions without an id show the queue with Approve / Reject buttons for each request.
- Notifications: received invitation or join request and transfer offer (Accept / Reject), ticket transfer offer (Accept / Reject / Open on the website, since v1.144.0), new queued request for staff (Approve / Reject), schedule alerts ("🔕 Stop alerts", "🔕 Stop all schedule alerts").

How it works: each button carries a bot command in its `callback_data` (`app/services/bot_keyboard.py`, prefixes `c:` run, `m:` menu rewritten in place, `k:` ask for confirmation, `y:` confirmed, `x` cancel; a command over 64 bytes is stored in Redis for 7 days and the button carries a token). On tap `_handle_callback_query()` builds a message with that command and passes it to `process_message()` (`app/bot/dispatch.py`), the same path as typed messages: same permission and state checks. A tampered `callback_data` is therefore equivalent to a typed command. Staff › Schedule uses its own `sp:` callbacks (see below), Live photos the `lp:` callbacks (see "Live photos to the infopoints"). `notify_user()` accepts `telegram_buttons_fn` to attach buttons to a notification.

### Button text (v1.140.0)

Each menu entry has one name per language, which is the command people type (`name_it`/`name_en`, no spaces: `/myroom`), and one button text per language (`label_it`/`label_en`, spaces allowed: "My room"). The button text appears on the button, in the menu listing and in the path at the top of the message. If it is empty, the bot uses the name with `_` turned into spaces and a capital first letter (`room_name` → "Room name"). Set it in Telegram › Menu, "Button text (IT/EN)" fields; picking an action from the registry fills them with the default text (`ACTION_REGISTRY[group][action]['button']`). The Telegram › Menu list shows the button text with both commands in smaller type. The function that picks the text is `display_name()` in `app/bot/tree.py`.

### Event schedule alerts

- `/smetti_<id>`: turns off the Telegram alerts for schedule entry `<id>` (it is the "🔕 Stop alerts" button of the "in 15 minutes" and "in 5 minutes" messages); `/smetti` alone turns them off for every entry not started yet. Since v1.144.0 every alert also has the "🔕 Stop all schedule alerts" button (`/smetti`). Handled as a universal command in `app/bot/general.py` (`UNIVERSAL_COMMANDS`), before the tree navigation; logic in `stop_reminders()` (`app/services/schedule_alerts.py`).
- Main menu entry "🔕 Schedule alerts" (`generale.avvisi_programma`, since v1.144.0): shown only to users with alerts on entries not started yet (condition `has_schedule_reminders`). It lists the entries (10 at most, then "and N more") and has a button to turn them all off, with confirmation.
- Alerts (15 minutes before, 5 minutes before, at the start) are sent only to users who asked for them with the "Alert me on Telegram" button on the entry page. They are sent by an RQ job every minute (`scheduled_reminders_job`, `low` queue, seeded by `rq_worker.py`): the worker must be running. Cancelled entries send no alerts.

### Staff › Schedule (inline buttons)

Menu path: `/staff` → `/schedule` → `/list` (`programma` directory with the `event.manage` permission, seeded by `init-setup.py:seed_staff_schedule_menu()`, which moves `event.rooms.manage` to the `camere` subdirectory; since v1.128.0 `seed_infopoint_live_menu()` clears the filter from the `staff` directory, visible to whoever sees at least one of its items: see "Directory visibility"). The action opens an **inline button** menu: a single message the bot rewrites on every tap (`editMessageText`), with Back and Close.

- Event (only when more than one is ongoing or upcoming) → day → room (with the number of entries) → entry → action.
- **Announce**: after confirmation it posts the entry (IT + EN) to the channels with "Schedule announcements" (`announce_entry`, `low` queue).
- **Cancel entry**: after confirmation it marks it cancelled (`is_cancelled`): it stays on the schedule struck through with the "Cancelled" label, and the 15/5/0-minute alerts stop. **Restore** puts it back.
- **Delay**: +5/10/15/30/60 minute buttons, or just type the number of minutes (e.g. `180` = 3 hours, 1 to 1440).
- **Postpone**: pick the day (from the entry's current day, or from today if that has passed, up to the last day allowed by the schedule), then the hour from a grid of 24 buttons and the minutes (00, 15, 30, 45). You can also type the time (`18:30`, `18.30`, `1830` or `18`) while the grid is open. The duration stays the same.
- **Change room**: buttons with the event's rooms.
- **Clear changes**: removes the change labels.

Changes go through `app/services/schedule_changes.py` (the same code as the admin editor) and always notify the channels with "Schedule changes" and whoever asked for alerts on the entry; clearing the changes notifies only if the entry was cancelled. Times use the system timezone, as in admin. The wait for a typed value (minutes or time) lasts 10 minutes (single slot `tg_expect_<chat_id>` in Redis, type `schedule`); any `/...` command or another button cancels it. Code in `app/services/schedule_bot.py` (the `callback_data` format is described at the top of the file); the webhook routes `callback_query` updates in `_handle_callback_query()`.

### Directory visibility (v1.128.0)

Rule in `node_visible()` / `directory_has_visible_child()` (`app/bot/tree.py`), used both when listing the menu and when executing:
- every item has its own filters (permission, `hide_if`, `visibility_condition`, room filters) plus the action's `min_permission` from `ACTION_REGISTRY` (previously checked only at execution);
- a directory **with children** (separators excluded) is visible only if at least one child is visible, recursively. Entering a directory with no visible child gives `staff_unauthorized` (except the room-management directory, which keeps its "no active room" message);
- a directory **without children** keeps the visibility given by its own filters.

Effect on the Staff directory: with no filter of its own, it is seen by whoever has at least one of its items (rooms `event.rooms.manage`, schedule `event.manage`, infopoint photo `infopoint.photo`). Media Crew see Staff with only the infopoint photo item; staff with none of these items (e.g. Cassa) no longer see an empty Staff directory. `seed_infopoint_live_menu()` (idempotent) copies the old directory filter (permission or `is_staff`) onto the children that had none and clears it from the directory.

### Live photos to the infopoints (v1.128.0)

Sending photos to the infopoint TVs (full rules in `README-INFOPOINT_EN.md`, "Live photos"). Code in `app/services/live_photo_bot.py` (IT/EN texts in `TEXTS`, refusal reasons from `live_photo_service.reason_message` with `_()` in the user's language).

| Item | Where | Filter |
|---|---|---|
| `foto_infopoint` / `infopoint_photo` 📸 | Staff (`ACTION_REGISTRY['staff']['foto_infopoint']`) | `permission='infopoint.photo'`, `min_permission='infopoint.photo'` |
| `manda_foto` / `send_photo` 📸 | root (`ACTION_REGISTRY['generale']['foto_infopoint']`) | `visibility_condition='can_send_live_photo'`: user who can send photos as public for an event right now (`current_event_for(user, 'public')`); condition also listed in the admin menu form ("Può mandare foto Live agli infopoint (pubblico)") |

- The item opens **photo mode** (`tg_photo_mode_<chat_id>` in Redis, `{event_id, source}`, 30 minutes renewed on every photo). With several possible events the bot asks which one. A public user who has not yet accepted the event rules sees the notice with the link and "✅ I have read and accept". Typing `/manda_foto` when sending is not possible gives the reason (e.g. private public profile, sending blocked).
- Photos (also as files) in photo mode: the webhook checks eligibility (immediate refusal with the reason), enqueues `process_live_photo_job` on the RQ `high` queue, which saves with `save_from_telegram` and sends the outcome only once the photo is saved ("Photo received and published" / "Photo received: it will go on air after the check" / refusal reason). A system error replies "The photo could not be saved… The staff has been notified" without a 500 (Telegram does not retry the update) and sends `send_staff_alert` (at most one every 5 minutes per type); with no worker on the `high` queue the sender gets "Photo queued" and the staff the alert. Details in README-INFOPOINT_EN.md. A photo outside photo mode: hint to tap the 📸 item. Free text in photo mode: reminder (after the schedule, sign-up and awaited-value flows, which take precedence).
- Albums: the first item's caption is cached per `chat + media_group_id` for 10 minutes and applied to items without a caption, including those already saved if the captioned item arrives later; the jobs can run in any order.
- Photos without a caption: as soon as the photo arrives, the bot asks for a caption, with a "➖ No caption" button; the next text, within the time set for the event, fills it in (v1.140.1, details in README-INFOPOINT_EN.md).
- Photo mode closes with any `/...` command, with "🚪 Leave photo mode" and with the `sp:` callbacks.
- Moderators (`infopoint.moderate` or `admin.all`, linked Telegram, active account): preview of the pending photo with its data and Publish / Reject; the first decision wins and every message is rewritten with the outcome (`infopoint_live_mod_messages`). Previews are sent by `notify_moderators_job` and every rewrite goes through `close_mod_messages` (jobs on the `low` queue): outcome, deletion ("Deleted by X", any status, from website or bot), event deleted, GDPR ("🔒 Photo removed (privacy request)", no personal data). Decisions on the website use `after_moderation(photo)` to update the same messages and notify the sender.

`lp:` callbacks (handled by `live_photo_bot` inside `_handle_callback_query()`; each callback re-checks permissions and ownership, a tampered callback is refused):

| Callback | Action |
|---|---|
| `lp:ev:<s\|p>:<event_id>` | event choice (staff / public) |
| `lp:acc:<event_id>` | accept the rules, then enter photo mode |
| `lp:mine` | the user's last 10 staff photos with status and 🗑 button (needs `infopoint.photo`) |
| `lp:exit` | leave photo mode |
| `lp:del:<id>` | deletion confirmation question (only the user's own staff photos) |
| `lp:dy:<id>` / `lp:dn:<id>` | confirm / cancel deletion |
| `lp:pub:<id>` / `lp:rej:<id>` | publish / reject (only `infopoint.moderate`; "Photo already moderated by X" if already decided; "Photo removed (privacy request)" if hidden by GDPR) |

---

## 6bis. Room self-service commands

Besides the static commands above, the bot exposes a dynamic navigation tree (`BotMenuNode`/`BotMenuService`, managed via Admin → Telegram Bot → Menu) with a branch dedicated to room management. They are not to be registered with BotFather: they appear and disappear at runtime depending on the user's state, and are documented here for those working on the code.

Every node in the bot's navigation tree carries both an Italian and an English name (`BotMenuNode.name_it`/`name_en`), and command resolution accepts either one regardless of the bot's configured language: every base command below therefore also works under its English form (`/available_rooms`, `/respond_invite`, `/respond_request`, `/respond_transfer`, `/invite`, `/transfer`, `/cancel_room`, `/leave`, `/remove`, `/room_name`, `/join_mode`, `/hide_from_list`, `/hide_dates`, `/show_dates`, `/show_rooms_type`, `/room_notifications`, `/room`, `/manage`). The exception is the dynamic ID-suffixed shortcuts generated inline in the lists below (`/invita_<id>`, `/richiedi_<id>`, `/accetta_*`, `/rifiuta_*`, `/conferma_*`, etc.): these are hardcoded in Italian in the bot's source and are sent as-is to English-speaking users too, so they are documented below exactly as they appear in a real chat.

**Invites and join requests** (actions directly under `/stanza`/`/room`, group `stanza_ricerca`; the `/stanza/cerca` (`/room/search`) node no longer exists, see "`/cerca` removed" below):

| Command | Visible when | What it does |
|---|---|---|
| `/camere_libere` / `/available_rooms` | you neither have nor own a room | Lists public rooms with free spots (`/richiedi_<id_camera>`) |
| `/rispondi_invito` / `/respond_invite` | you have at least one pending received invite | Lists received invites (`/accetta_invito_<id>` / `/rifiuta_invito_<id>`) |
| `/rispondi_richiesta` / `/respond_request` | you are the owner and have pending join requests | Lists received requests (`/accetta_richiesta_<id>` / `/rifiuta_richiesta_<id>`) |
| `/rispondi_trasferimento` / `/respond_transfer` | you have a pending received transfer proposal | Lists the proposal(s) (`/accetta_trasferimento_<id>` / `/rifiuta_trasferimento_<id>`) |

**Managing your own room** (`/stanza/gestione` / `/room/manage`, visible only if you have an active room; a guest sees only `/uscita`/`/leave`):

| Command | Role required | What it does |
|---|---|---|
| `/invita <id_member>` / `/invite <id_member>` | owner | Creates a pending invitation that the user accepts from the bot. Without arguments (menu entry "Invite") it shows the "📨 Choose a chat" button, which sends a single-use invite message instead |
| `/trasferimento` / `/transfer` | owner, if not blocked by staff | With no arguments, first lists the room's members, then users without a room (`/trasferimento_u<user id>`) |
| `/cancellazione` / `/cancel_room` → `/conferma_cancellazione` | owner, if not blocked by staff | Requires explicit confirmation before cancelling the room |
| `/uscita` / `/leave` → `/conferma_uscita` | guest (not owner) | Requires explicit confirmation before leaving the room |
| `/espelli` / `/remove` | owner, if there are guests | Lists active guests (`/espelli_u<user id>`) |
| `/nome_camera <testo>` / `/room_name <text>` | owner | Sets the room's custom name |
| `/modalita_adesione`/`/join_mode`, `/nascondi_lista`/`/hide_from_list`, `/nascondi_date`/`/hide_dates` | owner | Room settings (join mode, visibility in public list, date visibility) |
| `/date_disponibili`/`/show_dates`, `/elenco_camere`/`/show_rooms_type` | owner | Show respectively the dates and the types available for a change |
| `/notifiche_camera` / `/room_notifications` | there is at least one pending received notification (invite, request, or transfer) | Grouped summary with the command to satisfy each one |
| `/ritira <id>` | owner/guest, depending on the type | Withdraws a request/invite/proposal that you sent, before the other party responds. This one is registered as a universal shortcut reachable from anywhere, but **only in its Italian form**; the English tree name `/withdraw` also resolves, but (like every other command in this table) only when reachable from the current menu position or used as a full absolute path |

Implementation notes:
- Since v1.89.0 the dynamic commands below no longer appear in the text: they are the inline buttons of the lists (see "Inline buttons across the bot").
- The commands `/accetta_*`, `/rifiuta_*`, `/invita_<id>`, `/richiedi_<id>`, `/trasferimento_u<user id>`, `/espelli_u<user id>`, `/conferma_*` are dynamic shortcuts generated inline in the lists above: they call the same domain logic as the corresponding manual syntax (`<comando> <id> [rifiuta|reject]`, default = approve), which remains available. Unlike the base commands, these shortcuts are matched by a hardcoded Italian-only regex in the bot's source and are never translated.
- `trasferimento`/`cancellazione` (and generally every `gestione` action) respect the `EventRoom.self_service_locked` lock set by staff on a single room; `trasferimento`/`cancellazione`/`date_change`/`type_change` also have a dedicated `EventRoomSettings.*_enabled_for_users` flag that disables them for the whole event.
- The name shown in the lists is a clickable link to the public showcase (`shop.public_user_profile`) only if the user has an approved profile visible in the public list; otherwise it stays plain text.

---

### Review batch 2 (v1.141.0)

- **Pagination.** Long lists (staff queue, search, free rooms, invitations and requests, transfer recipients) show 10 entries per page with "‹ Previous" and "Next ›" buttons. A message over 4096 characters is split into several sends. The staff schedule caps its number of buttons.
- **Single wait state.** Each chat has one pending text input at a time (value after a button, schedule value, Live photo description). Every button press and every typed command clears it.
- **Join requests.** They are decided by id: `/accetta_richiesta_<id>` and `/rifiuta_richiesta_<id>`. The old commands by member number decide only when there is exactly one request, otherwise they show the buttons. `/aggiungi_` is an alias of `/invita_`. The old command also checks the room lock.
- **Room cancellation and settings.** Cancelling from the bot applies the same checks as the website. The outcome of the four room settings is verified. Service errors are shown in the user's language.
- **Commands from the tree.** Staff notifications and the text for users who already have a room build their commands from the menu tree (`bot_tree.staff_command_hints`). If reading the tree fails, the notification is sent without buttons. The language entry is available from every folder and `/lingua` is case-insensitive.
- **Ticket and profile.** The QR code is the same as the website's; if it cannot be generated the bot says so (`qr_unavailable`). Event name, username, first and last name are escaped. The profile is read from its latest version and the location from the ticket's event. An empty fixed text shows the menu. Photo mode messages carry the Home button.
- **Taps and `/start`.** A double tap does not duplicate the menu ("message is not modified"). The button answer is sent after execution and the error also appears in the toast. `/start` goes through a router: link token, unknown payload from a linked chat leads to the menu, `inv_` and `tr_` prefixes are reserved for batches 4 and 5. Linking from a new chat notifies the old one. In groups, unlinked chats get no reply.
- **Ticket transfer.** `respond_to_ticket_transfer` commits and re-reads the row with `with_for_update().populate_existing()` before checking the status. A second reply on the same transfer gets "already handled".

### Active event (v1.142.0)

A user can hold paid tickets or rooms for several events that have not ended. The bot works on one of them, the active event (`app/bot/active_event.py`).

- **Candidates.** `candidate_events(user)`: events where the user has a paid ticket order or an active room, ordered by start date and id. The result, together with the resolved active event, is computed once per request and kept in `request.environ` (never in `flask.g`, which survives across requests in tests). The memo applies only to requests of the `telegram` blueprint (webhook and link pages): the `test_request_context` the RQ worker keeps open for the whole process life has endpoint `shop.index`, so nothing is memoised there. `set_active_event` drops both.
- **Resolution.** `get_active_event(user)` returns the event saved in `User.telegram_active_event_id` if it is still a candidate, otherwise the default room event, otherwise the first candidate. It does not write to the DB. `has_choice(user)` is true with more than one candidate.
- **Choosing.** `/event` (alias `/evento`) lists the candidates in pages, with ✅ on the active one. `/evento_<id>` saves the choice, resets the tree position and shows the home menu. The command can come from a button, so `set_active_event` refuses an event that is not among the user's candidates (`event_pick_invalid`). `/home` and the submenus show a header with the active event and a "Change event" button, only when the user has more than one candidate. The event id is cleared by GDPR anonymisation.
- **What follows it.** Rooms (`room_event`: the active event only when room management is `internal`), `/biglietto` (`active_ticket_order`: the oldest paid order on the active event), `/location`, Staff › Schedule (`schedule_bot.start` opens the days of the active event directly when it has a schedule, with the button back to the event list). The `valid_ticket` and `valid_membership` visibility conditions use the active event even with external room management. With no active event, `/location` shows the next active event of the portal.

### Orders and QR codes (v1.142.0)

- `/ordini` lists every paid ticket order for events that have not ended, newest first, in pages of 10 (`‹ Previous` / `Next ›`, absolute node command with `p<N>`). Each order has a `📸 QR #<order_uid>` button (string `order_qr_button`) that sends `/qr_<id>`.
- `/qr_<id>` is a universal command (`is_qr` / `handle_qr` in `UNIVERSAL_COMMANDS`) and sends the QR code with `send_ticket_qr(ctx, order)`, the same function used by `/biglietto`. The command can come from a button, so it always checks that the order belongs to the user, is `paid`, has `order_kind='standard'`, has a ticket line and belongs to an event that has not ended; otherwise it answers `no_tickets`.

### Review batch 4 (v1.143.0)

- **Buttons by user id.** Expelling and transferring use `/espelli_u<id>` and `/trasferimento_u<id>`, with the internal user id, so other people's membership numbers never appear in buttons. The transfer list also includes members who have not been admitted yet. `/trasferimento_u<id>` only accepts people in that list (`_transfer_candidates`): for any other id it replies "No users found" and says nothing more. Commands typed by hand with the membership number still work and are the only way to reach a private profile.
- **`/cerca` removed.** The list of users without a room is gone: invite from a chat (below) or by membership number. The `cerca` menu nodes are deleted by migration `a4c8e2f6b1d3`.
- **Amounts in changes.** Date changes and type changes show the amount to pay or the credit coming back before the confirmation (`/conferma_data_*`, `/conferma_tipo_<id>`). The change entries are hidden from the menu when staff has disabled the feature for the event.
- **Invite with a full room (v1.144.2).** When the active occupants have reached capacity (`EventRoom.free_places` is 0), "Invite" does not appear under Manage room, `/invita` without an argument replies that the room is full without the chat picker button, and the inline query returns no results. Joining from the invite message was already blocked by `invite_link_block_reason`.
- **Ask to join (v1.144.1).** The `richiedi` entry no longer appears in the menu: it did the same job as "Free rooms" but asked for the owner's membership number. `/richiedi` without an argument shows the free rooms list; `/richiedi <membership number>` typed by hand still works. The "Invite" text no longer mentions the membership number.
- **Join request.** From the free rooms list, the request button warns that the owner will receive the requester's Telegram contact and asks for confirmation (`/conferma_richiedi_<room id>`). The message to the owner has the name, a link to the public profile if there is one, the `@username` and a `tg://user?id=` link. Requests made from the website share no contact.
- **Invite from chats.** The "Invite" menu entry shows the "📨 Choose a chat" button, which opens Telegram's chat picker (inline mode) limited to private chats; `handle_inline_query` returns the invite only when `chat_type` is `sender` or `private`. Every inline query creates a new token, before any chat is chosen. The token is valid for 7 days and is consumed by the first successful entry; a refusal for missing requirements leaves it valid. The invitee gets a message with an Accept button. The typed `/invita <n>` command works differently: it creates a pending invitation that the person accepts from the bot. Requirements are checked when they accept. The owner gets a notice with Accept and Expel buttons. Users who have not linked their account go through the deep link `/start inv_<token>`: they link the account and tap Accept again. The token is voided if the room changes owner. The webhook handles `inline_query` (`app/bot/room_invite_link.py`).
- **Staff rejection with a reason.** The queue's Reject button (and the one in staff notifications) no longer asks for confirmation: it answers `staff_reject_reason_prompt` and waits for text. The next free text becomes the reason (up to 500 characters) and reaches whoever made the request; the "Reject without a reason" button sends `<command> <id> reject -`. The prompt only appears while the request is still `pending_staff_approval`. Approve keeps its confirmation. In `dispatch.py` the first token of the awaited command is only its first word, because the awaited command now has several words.

**Deploy steps.**
1. In BotFather, turn on inline mode for both bots (`/setinline`, with a placeholder text).
2. Register the webhook again (Communications › Telegram › Register webhook): `allowed_updates` now includes `inline_query`. Check with `getWebhookInfo`.
3. `python upgrade-db.py` for migration `a4c8e2f6b1d3`.

### Review batch 5 (v1.144.0)

- **Transfer your ticket.** Main menu entry "🔁 Transfer your ticket" (`generale.cedi_biglietto`, `/cedi`, in English `/transfer_ticket`) with the condition `has_transferable_ticket`: it appears when the user has a paid ticket for an event that has not started and can transfer it, or has a classic offer still open, so they can reach Withdraw. With several tickets it asks which one. The same flow starts from the "🔁 Transfer your ticket" button under the QR photo of `/biglietto`; while a transfer is in progress that button becomes Withdraw. Code in `app/bot/ticket_transfer.py`; the transfer rules live only in `app/ticket_transfer_service.py`.
- **Choosing a chat.** `/cedi_<order id>` shows "📨 Choose a chat" (`switch_inline_query_chosen_chat`, query `cessione <id>`, private chats only) and "🔎 Search by email or username". The message sent to the chat carries an Accept button (`tc:<token>`). The token lives in Redis for 7 days and never past the start of the event; the per-order counter `tg_ticket_offer_gen_<id>` outlives every token. A new token only restarts the counter's lifetime and never rewrites its value; Withdraw raises it with an atomic INCR, so a message created at the same moment cannot take it back. "↩️ Withdraw the transfer" (`/ritira_cessione_<id>`, with confirmation) takes a lock on the order, voids every message already sent and withdraws the open classic offer, even when it is already in the staff queue. If the recipient has just accepted, it replies that it is too late (`tt_withdraw_too_late`).
- **Accept in the chat.** The tap creates the transfer to whoever taps and accepts it straight away (`create_ticket_transfer(..., notify=False)` and `respond_to_ticket_transfer`), with a lock on the order and the website's checks. If the event requires staff approval, the transfer goes to the queue. Without a valid membership the offer stays pending and the recipient gets a button to `/tickets/transfers/received`, where they renew and accept. Users who have not linked the bot go through the deep link `/start tc_<token>`. After the outcome the chat message loses its button. The token is used up when Accept creates the transfer; a refused attempt (e.g. the person who taps already has a ticket) leaves it valid. When the acceptance comes from the deep link the chat message cannot be edited and keeps its button: after a no-membership outcome, a new tap by the same person points to the website again for the renewal (`tg_ticket_offer_wait_<token>`). When the sender can no longer transfer the ticket, the recipient reads "This transfer is no longer available" instead of the error written for the owner. An unexpected error after the transfer is created cancels it, and the token stays valid for another try.
- **Search by email or username.** The Search button (`/cerca_cessione_<id>`) asks for the text and passes it to `/cedi_<id> <text>`. It needs at least 3 characters or a full email address; membership numbers (8 digits) are not searched. Results come from `find_transfer_candidate`: one button per person showing only the name (`public_name` only when the profile is public, otherwise the username, as in the website autocomplete; `/cedi_<id>_u<user id>`), then the confirmation `/conferma_cedi_<id>_u<user id>`, which repeats every check under the lock and creates a classic offer. Email addresses and membership numbers never appear in the reply, and a second tap on Confirm finds the open offer without creating another one. A missing membership does not block the offer, as on the website.
- **Received offers.** The Telegram notice "has offered you the ticket" has Accept, Reject (with confirmation) and "🌐 Open on the website" buttons, replacing the link to copy. `/accetta_cessione_<id>` and `/rifiuta_cessione_<id>` follow the order of checks in `transfer_respond`: offer status, recipient requirements, membership last (without a membership the reply carries the website button). Someone else's offer, a closed one or a missing one all get the same message. `/biglietto` also lists pending offers with their buttons; with no tickets of their own the user sees only the offers.
- **No duplicates.** The bot sends no message of its own to a user who already gets the service's Telegram notice for the same outcome (`_service_notifies_on_telegram`, the same check as `notify_user`). Transfer completed: the service notifies both, and the bot writes only to whoever has Telegram notifications off. Staff queue: the service notifies staff, and the bot writes to sender and recipient. Rejection: the service writes to the sender, the bot to whoever rejected.
- **Schedule alerts.** "🔕 Schedule alerts" entry and button to turn all alerts off: see "Event schedule alerts".
- **Postpone from the staff schedule.** Hour grid (`sp:ph:<entry>:<day>:<HH>`) and minutes (`sp:pt:<entry>:<day>:<HHMM>`): see "Staff › Schedule".
- **Suggested usernames.** During sign-up from the bot, up to 4 valid and free usernames derived from the Telegram name appear as buttons (`rg:s<n>`), also after a username error.

**Deploy steps.** `python upgrade-db.py` for migrations `b5d9f3a7c2e1` (Schedule alerts entry) and `c6e2a8d4f1b9` (Transfer your ticket entry), then `printf '3\n' | docker exec -i connet_web python init-setup.py`. The webhook does not change: `inline_query` has been on since batch 4.

---

## 7. Sending messages from the portal

### Language of user-facing messages (v1.109.2)

Telegram messages sent to a user (rooms, ticket transfer, cron reminders and cancellations) are always in the language of the user's profile, never in the language of the page or of the user who triggered the send. Rules for new messages:

- text via `_()` with named placeholders (`_('... %(room_name)s ...', room_name=...)`), never an f-string inside `_()`;
- build the text in a zero-argument function passed as `telegram_text_fn` to `notify_user`, which evaluates it inside `recipient_locale(recipient language)`; model-derived names (event, room, tier) must be wrapped in `recipient_text`;
- Telegram HTML markup (`<b>`, links) stays in the translated string; button labels (`bot_keyboard.button(_('✅ Accetta'), ...)`) are translated in the same function.

### HTML escaping and staff language (v1.110.5)

- Messages use `parse_mode=HTML`: a `<`, `>` or `&` in a value written by users or staff (rejection reason, room name, nickname, notes) makes Telegram reject the whole message ("can't parse entities"). Markup (`<b>`, `<i>`, `<a href>`) lives only in the msgids; interpolated values must be escaped.
- In texts built with `_()` and evaluated by `notify_user` (`telegram_text_fn`), `notify_staff_telegram_queue` and `notify_user_telegram` escaping is automatic: `gettext()` in `app/utils/i18n.py` (imported as `_` in the modules that build messages) inside `telegram_html_mode()` escapes the text values of placeholders and does not re-escape nested results. Never apply `%` or `.format()` to the result of `_()` with user values: always pass placeholders as named arguments.
- Outside those blocks (f-strings, direct `send_telegram_message`) use `tg_escape(value)` (`app/utils/i18n.py`, re-exported by `app/telegram_service.py`) or `html.escape(str(value), quote=False)`.
- Fallback: `send_telegram_message`, `edit_telegram_message` and `send_telegram_photo`, on a 400 "can't parse entities" response, retry once with the tags stripped (entities decoded) and log a warning.
- Staff: `notify_staff_telegram_queue(messages, command_hints, permission_slug)` takes `messages` as a zero-argument function using `_()` and evaluates it for each recipient inside `recipient_locale` (their profile language, `it` if unset); the `{'it','en'}` dict is still accepted. `command_hints` stays a per-language dict. The mail to the shared MAIL_SALES mailbox and `send_staff_alert` (technical alerts to the staff group) stay in Italian.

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

The header `🚨 SISTEMA WILDOUT 🚨` is prepended to the message (a literal string in the code, not yet updated for the ConNet Suite rebrand). With `DEBUG=True` (development) the `🧪 SVILUPPO 🧪` tag is also prepended and the email subject becomes `[WildOut][SVILUPPO] Segnalazione staff`; in production (`DEBUG=False`) the message is unchanged. The tag shows which environment the alert came from, because both hosts send to the same Telegram group and mailbox. Besides the Telegram group, by default (`also_email=True`) the function sends an email to `MAIL_LOGS` (falling back to `MAIL_SALES`). It is the function ~40 call sites use to alert staff, so every report reaches both channels without wiring them one by one. Pass `also_email=False` only for routine information (e.g. "broadcast completed successfully"), where an email would be noise.

### Admin-only alert (private DM, not the Staff group)

```python
from app.telegram_service import notify_admins_telegram_alert

notify_admins_telegram_alert("Alert text")
```

Unlike `send_staff_alert` (Staff group, visible to everyone), this function sends a 1:1 DM to every user with a linked `telegram_chat_id` **and** the `admin.all` permission. It is used for sensitive operations that the whole staff should not see (today: GDPR anonymization, see `README-GDPR_EN.md`); the prepended header is `🔒 GDPR`.

### Mass broadcast (asynchronous)

```python
from app.telegram_service import send_mass_telegram

chat_ids = [123456, 789012, ...]  # lista di chat_id
send_mass_telegram(chat_ids, "<b>Annuncio a tutti</b>")
```

Enqueued on Python-RQ (`low` queue, `job_queues.low.enqueue`, see also `CLAUDE.md`, "Job asincroni" section) and runs in the RQ worker, not in a thread of the web process, with rate-limiting at 20 msg/sec (Telegram limit: 30/sec). On completion it sends a report to the staff group (`also_email=False`, routine information).

### Telegram channels

Table `telegram_channels` (`TelegramChannel`: name, `chat_id`, active, `schedule_alerts`, `announcements`), managed in `/admin/communications/telegram` ("Telegram channels" card, `admin.settings` permission): add, edit, delete and test message. The bot must be an **administrator** of the channel; code `@channelname` (public channels) or numeric id `-100…`. In the same panel the "One or more Telegram channels" recipient posts a message to the chosen channels (`telegram.send_global_msg`, personalization variables left empty). Channels with "Schedule changes" automatically receive (IT + EN) the alerts when a schedule entry is delayed, postponed, cancelled or changes room (`notify_schedule_change`); channels with "Schedule announcements" receive the announcements sent by staff from the bot (Staff › Schedule › Announce).

### Photo/QR Code

```python
from app.telegram_service import send_telegram_photo

send_telegram_photo(chat_id, image_bytes, caption="<b>Didascalia</b>")
```

---

## 8. Webhook security

- IP verification: in production (`DEBUG != 1`) webhook requests are accepted only if they come from Telegram's official subnets (`149.154.160.0/20` and `91.108.4.0/22`). In development this check is disabled.
- Secret path: the webhook uses `secrets.compare_digest` to compare the secret in the URL, preventing timing attacks.
- CSRF exempt: the webhook endpoint is excluded from Flask-WTF's CSRF protection, because incoming requests from Telegram carry no token.
- Linking from private chats only: `/start <token>` is ignored when `chat.type != 'private'`. From a group the stored `chat_id` would be the group's, and every member would act as the linked user.
- Names in HTML messages: bot messages use `parse_mode=HTML`. Public nickname and room name are normalized on save (`safe_display_text`: `<`, `>`, `&` → ‹ › ＆), and error texts from services are escaped before sending.
- Room self-service: staff lock and per-event flags also apply to bot commands (see README-ROOMS_EN.md, "Locks and switches").
- Repeated updates: if the webhook response is late or fails, Telegram resends the same update. `_first_telegram_update` drops an `update_id` already received (Redis key `tg:update:<id>`, 24 hours) answering `{'status': 'duplicate'}`, so a command is never executed twice. If Redis is unavailable the update is processed.

---

## 9. Quick troubleshooting

| Problem | Likely cause | Solution |
|----------|----------------|-----------|
| The bot doesn't respond to commands | Webhook not registered or wrong URL | Re-run `setWebhook` and check `getWebhookInfo` |
| `last_error_message: 403` | Server IP unreachable from Telegram | Check firewall/reverse proxy |
| No message reaches the staff group | `TELEGRAM_STAFF_GROUP_ID` empty or wrong | Verify the ID with `getUpdates` |
| Token expired at linking | The user took more than 10 minutes | Generate a new link from the portal |
| `Unauthorized IP Origin` in logs | Request not coming from Telegram | Normal if someone tries to hit the webhook directly; can be ignored |
| The bot sends messages in development | `DEBUG=1`/`True` does not disable Telegram sending (the cache is always Redis, regardless of `DEBUG` - see `config.py`) | Use a separate bot (dedicated token/staff group) for the development environment |

---

## 10. Code architecture (v1.139.2)

`app/blueprints/telegram.py` holds the routes (linking, unlinking, `/link/<token>`, webhook) and `_handle_callback_query()`. The command logic lives in the `app/bot/` package:

| File | Contents |
|------|----------|
| `dispatch.py` | `process_message(message, edit_message_id=None)`: routing for every typed message or tapped button; `reverse_link_token()` for linking started from the bot |
| `context.py` | `BotContext`: message, chat, text, first token, user, languages, tree index, position, strings; methods `t()`, `reply()`, `menu()` |
| `registry.py` | `ACTION_REGISTRY`: actions that can be assigned to menu items, with `min_permission`. Also used by the admin editor and `init-setup.py` |
| `tree.py` | Tree index, position and pending input in Redis, visibility rules, menu rendering |
| `strings.py` | IT/EN string dictionary (`build_bot_strings`) |
| `general.py` | `UNIVERSAL_COMMANDS` and `GENERAL_ACTIONS` (profile, orders, ticket, location, myroom, fixed text) |
| `rooms.py` | `ROOM_REGEX_COMMANDS` and `ROOM_ACTIONS` (room search and room management) |
| `staff.py` | `STAFF_ACTIONS` (staff queue and decisions, Schedule, Live photos) |

`_process_message` in the blueprint stays as an alias of `dispatch.process_message`, used by `_handle_callback_query()`.

### Routing order

1. `/start`: prefix router. A payload shaped like a link token (`LINK_TOKEN_RE`) links the account, private chats only, and clears pending waits and photo mode; the `inv_` and `tr_` prefixes are reserved for batches 4 and 5; an unknown payload carries on as a plain `/start`.
2. Unlinked user: button to link or sign up (`bot_signup`). In groups, unlinked chats are ignored without a reply.
3. Photo for the Infopoint Live.
4. "Fused" commands with the id at the end (`/staff_camere_cancellazione_80` becomes `/staff_camere_cancellazione 80`). For this reason the menu editor refuses items whose fused path matches a built-in command (`RESERVED_COMMAND_NAMES` in `app/bot/registry.py`, checked by `BotMenuService.reserved_name_clash` on creation, on renaming including descendants, and on moving): an item called `qr` would send `/qr_12` to the item instead of the QR handler. `cedi` and `lingua`/`language` are left out of the list because they are menu items made on purpose.
5. Free text, in this order: Live photo caption (`photo_caption`), value for Staff › Schedule (`schedule`), corrected sign-up email, value for a pending command (`command`), photo mode instructions. Waits live in a single slot per chat (`tg_expect_<chat_id>`, `app/bot/chat_state.py`); every typed command and every button press clears it. The `BotContext` is built after this step, with the final text and first token.
6. `UNIVERSAL_COMMANDS`: `(recogniser(ctx), handler(ctx, parts))` pairs for `/ritira`, `/smetti`, `/back`, `/home`, `/lingua`, `/evento`, `/qr_<id>`, checked before the tree.
7. `ROOM_REGEX_COMMANDS`: `(regex, handler(ctx, match))` pairs matched against `ctx.first_token`, for room commands whose name carries a value (`/data_in_…`, `/invita_…`, `/accetta_…`, `/conferma_cancellazione`, …).
8. Tree resolution (absolute path or short name relative to the position), with these checks: the item's effective permission, the visibility condition, the action's `min_permission`, and a directory needing at least one visible child.
9. For an action item, the handler registered for `(action_group, action_key)` in `GENERAL_ACTIONS`, `ROOM_ACTIONS` or `STAFF_ACTIONS` (the keys do not overlap).
10. Otherwise: the menu for the current position, or the help message.

Each handler returns the webhook status (`'ok'`, `'forbidden'`, `'error'`, …) and `process_message` responds with `jsonify({'status': ...}), 200`. For a button command (`callback=True`) `process_message` returns the pair (response, toast): the toast is the first line of the first error sent with `ctx.reply`, up to 200 characters, and the blueprint passes it to `answer_callback_query` only after execution.

### Adding a command or an action

- New action for menu items: key in `ACTION_REGISTRY` (`registry.py`), a `handle_xxx(ctx, node, parts)` function in the group's module, an entry in its table (`GENERAL_ACTIONS`, `ROOM_ACTIONS` or `STAFF_ACTIONS`). The menu item is created from the admin editor or by a seed function in `init-setup.py`.
- Command with no menu item, valid from any position: a recogniser/handler pair in `UNIVERSAL_COMMANDS`.
- Room command whose name contains a value: a regex in `ROOM_REGEX_COMMANDS`. Order matters: the first matching regex wins.
- Strings: an IT/EN key in `strings.py`, read with `ctx.t('key')`. Replies go through `ctx.reply(text, button_rows)`; menus through `ctx.menu(...)`, which rewrites the message after a tap on a menu button.

### Tests

`test/tg_harness.py` sends messages through the real webhook without calling Telegram. It provides the `tg_bot` fixture, which records sent messages, edited messages, photos and callback answers; the helpers `write` (typed message), `tap` (button tap) and `post_update`; button lookup (`buttons`, `find_button`); and the builders `tg_user`, `staff_user` and `room_scenario`. Tests import it with `from tg_harness import ...`.

The bot tests are in `test/test_tg_harness.py`, `test/test_bot_generale.py`, `test/test_bot_staff.py`, `test/test_bot_camere_proprietario.py` and `test/test_bot_camere_ospite.py`, alongside the existing `test_bot_*` and `test_telegram_*` files. `test/test_telegram_texts.py` compares the string dictionary with the snapshot in `test/fixtures/telegram_texts_snapshot.json`.
