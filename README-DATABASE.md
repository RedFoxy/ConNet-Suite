# Struttura del Database - ConNet Suite

*[Read in English](README-DATABASE_EN.md)*

Il database è gestito da **Flask-SQLAlchemy** con **Alembic** per le migrazioni. Il DBMS di riferimento è **MySQL/MariaDB** in produzione. Per applicare le migrazioni usare sempre `python upgrade-db.py` (mai `flask db upgrade` direttamente).

---

## Mappa delle tabelle

```
app_settings
permissions ──────────────────────────────────────────┐
roles ────────────────────────────────────────────┐    │
  └── roles_permissions (M:N) ────────────────────┘────┘
users ───────────────────────────────────────────────┐
  └── users_roles (M:N) ──────────────────── roles  │
  └── user_profiles (versionate, 1:N) ───────────   │
        └── profile_participation_roles (M:N)        │
  └── user_socials (1:N)                             │
  └── user_notes (1:N, autore + soggetto)            │
  └── event_badges (1:N)                             │
  └── badge_scan_logs (1:N, staff + scansionato)     │
  └── system_logs (1:N, autore)                      │
  └── orders (1:N) ───────────────────────────────┐  │
        └── order_items (1:N)                       │  │
        └── order_rooms (1:1)                       │  │
        └── receipts (1:1)                          │  │
        └── linked_order (self-ref FK)              │  │
        └── cascade_parent (self-ref FK)             │  │
carts ──────────────────────────────────── users   │  │
  └── cart_items (1:N)                              │  │
events ──────────────────────────────────────────  │  │
  └── event_translations (1:N)                      │  │
  └── event_tickets ─────────────────── orders ────┘  │
        └── event_tickets_translations (1:N)            │
        └── ticket_included_gadgets ─────── gadgets      │
  └── event_gadgets (catalogo legacy per-evento)         │
        └── event_gadgets_translations (1:N)            │
        └── event_gadget_variants (1:N)                 │
  └── event_options                                     │
        └── event_options_translations (1:N)            │
  └── event_room_availability ──── location_rooms       │
  └── event_room_pool_availability ── location_room_pools│
  └── event_room_settings (1:1)                          │
  └── event_rooms (gestione camere avanzata) ── orders   │
        └── event_room_occupants (1:N)                   │
        └── room_invitations (1:N)                       │
        └── room_ownership_transfers (1:N)                │
        └── room_cancellation_requests (1:N)              │
        └── room_date_change_requests (1:N)               │
        └── room_type_change_requests (1:N)               │
        └── room_payments (1:N)                           │
  └── event_staff_groups (1:N)                            │
        └── event_staff_group_translations (1:N)          │
        └── event_staff_members (1:N)                     │
              └── event_staff_member_translations (1:N)   │
  └── event_schedule_entries (1:N)                        │
        └── event_schedule_entry_translations (1:N)        │
  └── event_schedule_legend_items (1:N)                    │
        └── event_schedule_legend_item_translations (1:N)  │
  └── event_schedule_stages (1:N)                          │
        └── event_schedule_stage_translations (1:N)        │
badge_templates ──────────────────────── events, event_tickets, event_badges
locations                                               │
  └── location_rooms                                    │
        └── location_rooms_translations (1:N)           │
  └── location_room_pools                                │
gadgets (catalogo globale, slegato dagli eventi)          │
  └── gadget_translations (1:N)                           │
  └── gadget_variants (1:N)                                │
  └── event_shop_gadgets (M:N con events)                  │
  └── ticket_included_gadgets (M:N con event_tickets)       │
  └── order_gadget_distributions (1:N, tracciamento consegna)│
refund_records / credit_ledger_entries / refund_locks (rimborsi e credito residuo, legate a users/orders)
participation_roles                                     │
  └── participation_roles_translations (1:N)            │
coupons                                                 │
documents                                               │
custom_pages                                            │
  └── custom_pages_translations (1:N)                   │
page_seo_meta (per page_key + lang, override editoriale)
page_seo_settings (per page_key, noindex/canonical_override)
volunteer_departments                                   │
  └── volunteer_departments_translations (1:N)           │
  └── volunteer_application_departments (M:N) ── volunteer_applications
volunteer_applications                                   │
  └── volunteer_application_notes (1:N)                   │
  └── volunteer_application_attachments (1:N)              │
dealer_applications                                       │
  └── dealer_application_notes (1:N)                        │
panel_applications                                         │
  └── panel_application_notes (1:N)                          │
page_welcome_translations                                    │
page_faqs                                                     │
  └── page_faq_translations (1:N)                              │
notifications ──────────────────────────────────── users, orders
bot_menu_nodes (albero self-referenziale, bot Telegram)
runts_fiscal_years                                             │
  └── runts_fiscal_year_supplements (1:1)                       │
  └── runts_expenses (1:N)                                       │
runts_model_d_lines                                               │
  └── runts_category_mappings (1:N)                                │
  └── runts_income_overrides (1:N) ── order_items                   │
```

---

## Tabelle di configurazione

### `app_settings`
Impostazioni runtime modificabili dall'admin senza riavviare l'app. Lette/scritte tramite `SettingsService` con cache Redis (TTL 3600s).

| Colonna | Tipo | Note |
|---------|------|------|
| `key` | PK `String(50)` | Slug identificativo (es. `STRIPE_SECRET_KEY`) |
| `value` | `Text` | Valore serializzato come stringa |
| `value_type` | `String(20)` | `string`, `int`, `bool`, `float`, `json` |
| `description` | `String(200)` | Descrizione leggibile per il pannello admin |
| `is_public` | `Boolean` | Se `True` il valore è accessibile senza auth |
| `updated_at` | `DateTime` | Aggiornato automaticamente ad ogni scrittura |

---

## Tabelle ACL (permessi e ruoli)

### `permissions`
Capacità atomiche del sistema.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `slug` | `String(64)` unique | Es. `event.checkin`, `admin.all`, `finance.refund` |
| `name` | `String(128)` | Nome leggibile |
| `description` | `String(255)` | |

### `roles`
Insiemi di permessi assegnabili agli utenti.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `name` | `String(64)` unique | Es. `Admin`, `Cassa`, `Check-in` |
| `description` | `String(255)` | |

### `roles_permissions` *(tabella M:N)*
| Colonna | Note |
|---------|------|
| `role_id` | FK → `roles.id` |
| `permission_id` | FK → `permissions.id` |

### `users_roles` *(tabella M:N)*
| Colonna | Note |
|---------|------|
| `user_id` | FK → `users.id` |
| `role_id` | FK → `roles.id` |

> **Nota:** il permesso `admin.all` è un bypass globale - chi lo possiede supera qualsiasi controllo `has_permission()`.

---

## Tabelle utenti

### `users`
Credenziali di accesso e dati tecnici di autenticazione.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `username` | `String(64)` unique | |
| `email` | `String(120)` unique | |
| `password_hash` | `String(256)` | Werkzeug `generate_password_hash` |
| `is_verified` | `Boolean` | Verifica email completata |
| `telegram_chat_id` | `String(50)` unique | ID chat Telegram collegata |
| `telegram_invite_sent` | `Boolean` | Cron: invito già inviato |
| `onboarding_reminder_count` | `Integer` | Cron: numero reminder onboarding inviati |
| `totp_secret` | `String(32)` | Segreto 2FA (TOTP) |
| `security_stamp` | `String(36)` | UUID rigenerato ad ogni cambio password/email - invalida sessioni vecchie |
| `last_login` | `DateTime` | |
| `created_at` | `DateTime` | |
| `refund_iban` | `String(34)` nullable | IBAN preferito per rimborsi in uscita |
| `refund_iban_holder` | `String(120)` nullable | Titolare del conto, se diverso dal socio |
| `refund_method` | `String(10)` nullable | `iban` / `paypal` - preferenza di rimborso salvata dall'utente |
| `refund_paypal_email` | `String(120)` nullable | Email PayPal preferita per rimborsi in uscita |

### `user_profiles`
Scheda anagrafica dell'associato. **Versionate**: ogni modifica che richiede approvazione crea una nuova riga; solo quella con `is_latest=True` è la corrente. Le versioni storiche restano per audit.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `user_id` | FK → `users.id` | |
| `is_latest` | `Boolean` | `True` solo sulla versione corrente |
| `status` | `String(20)` | `draft`, `pending_approval`, `approved`, `rejected`, `expelled` |
| `version_reason` | `String(255)` | Motivo della revisione |
| `admin_delibera` | `String(255)` | Numero delibera consiglio direttivo |
| `admin_rejection_reason` | `Text` | Motivazione rifiuto |
| `admin_decision_at` | `DateTime` | Data della decisione admin |
| `updated_by_id` | FK → `users.id` | Staff che ha modificato il profilo |
| `id_member` | `String(8)` index | **Pubblico** - 8 cifre numeriche, stampato su badge e QR. Non è una credenziale |
| `card_token` | `String(16)` index | **Segreto** - 16 caratteri alfanumerici, usato per autenticare operazioni sensibili |
| `membership_paid` | `Date` | Data di versamento quota sociale |
| `first_name`, `last_name` | `String(64)` | |
| `birth_date` | `Date` | |
| `gender` | `String(20)` | |
| `birth_country`, `birth_province`, `birth_city` | `String` | |
| `fiscal_code` | `String(50)` | Obbligatorio per residenti/nati in Italia |
| `address`, `address_zipcode`, `address_province`, `address_city`, `address_country` | `String` | Residenza |
| `phone_number`, `phone_country_code` | `String` | |
| `telegram_handle` | `String(64)` | Username Telegram (senza @) |
| `allergies` | `Text` | |
| `special_support` | `Boolean` | Richiede supporto speciale all'evento |
| `terms_accepted`, `privacy_policy_accepted`, `media_release_accepted`, `membership_fee_acknowledged`, `data_accuracy_confirmed` | `Boolean` + `DateTime` | Consensi con timestamp di accettazione (`*_accepted_at` / `*_confirmed_at`) |
| `guardian_first_name`, `guardian_last_name` | `String(64)` | Tutore per minorenni |
| `preferences_language` | `String(5)` | `it` / `en` - sovrascrive lingua di sistema |
| `preferences_timezone` | `String(50)` | Sovrascrive timezone di sistema |
| `preferences_date_format` | `String(20)` | Sovrascrive formato date di sistema |
| `show_in_public_list` | `Boolean` | Visibile nella lista pubblica soci |
| `receive_marketing` | `Boolean` | Consenso comunicazioni promozionali |
| `public_name`, `public_bio`, `public_avatar`, `public_fursuit` | `String`/`Text` | Dati profilo pubblico |

### `profile_participation_roles` *(tabella M:N)*
| Colonna | Note |
|---------|------|
| `profile_id` | FK → `user_profiles.id` |
| `participation_role_id` | FK → `participation_roles.id` |

### `participation_roles`
Ruoli di partecipazione all'evento (fursuiter, artista, venditore, ecc.). Distinti dai ruoli ACL - descrivono *come* l'utente partecipa, non cosa può fare nel sistema.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `slug` | `String(64)` unique | |
| `icon` | `String(64)` | Classe Bootstrap Icons |
| `is_active` | `Boolean` | |
| `display_order` | `Integer` | |

### `participation_roles_translations`
| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `role_id` | FK → `participation_roles.id` | |
| `lang` | `String(5)` | `it`, `en` |
| `name` | `String(128)` | |
*(unique su `role_id` + `lang`)*

### `user_socials`
Link ai profili social dell'utente (Instagram, Twitter, ecc.).

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `user_id` | FK → `users.id` | |
| `platform` | `String(32)` | Es. `instagram`, `twitter` |
| `handle` | `String(128)` | |
| `is_visible` | `Boolean` | Visibile sul profilo pubblico |

### `user_notes`
Note operative e disciplinari sugli utenti. Stack cronologico immutabile (solo aggiunta e modifica, mai cancellazione logica).

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `user_id` | FK → `users.id` | Soggetto della nota |
| `author_id` | FK → `users.id` | Staff che ha scritto la nota |
| `note_type` | `String(20)` | `admin` (solo gestori) o `staff` (visibile a check-in e sicurezza) |
| `content` | `Text` | |
| `is_edited` | `Boolean` | Flag audit per modifiche postume |
| `created_at`, `updated_at` | `DateTime` | |

---

## Tabelle GDPR

### `gdpr_erasure_requests`
Registro permanente delle richieste di anonimizzazione GDPR (diritto all'oblio) eseguite su un utente. Vedi `README-GDPR.md` per la logica completa.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `user_id` | FK → `users.id` | Indicizzato (`ix_gdpr_erasure_requests_user_id`) |
| `original_username` | `String(64)` | Username prima dell'anonimizzazione, congelato per audit |
| `original_email` | `String(120)` | Email prima dell'anonimizzazione, congelata per audit |
| `original_id_member` | `String(8)`, nullable | `id_member` del profilo al momento dell'anonimizzazione (colonna aggiunta in un secondo momento: `NULL` sulle righe create prima della sua introduzione) |
| `request_date` | `DateTime` | Data della richiesta originale (può precedere `executed_at`) |
| `request_channel` | `String(255)` | Canale con cui è arrivata la richiesta (email, ticket, ecc.) |
| `request_reason` | `Text`, nullable | Motivazione libera |
| `requested_logged_by_id` | FK → `users.id` | Staff che ha registrato la richiesta |
| `executed_by_id` | FK → `users.id` | Staff che ha eseguito l'anonimizzazione |
| `executed_at` | `DateTime` | |
| `guard_rail_snapshot` | `Text`, nullable | JSON con l'esito dei controlli al momento dell'esecuzione |
| `archive_path` | `String(255)`, nullable | Solo filename (non path assoluto) dell'archivio privato con i dati esportati prima dell'anonimizzazione, fuori da `/static` |

**Nota**: `user_id` non ha `ondelete='CASCADE'` né alcun cascade - la riga è pensata per restare anche se in futuro cambiasse la gestione dello `User` collegato. È **l'unico posto** dove sopravvivono username/email/member ID originali dopo un'anonimizzazione, visibile solo con `admin.all`.

### `gdpr_erasure_attachments`
Allegati a supporto di una richiesta di anonimizzazione (richiesta scritta dell'utente, delibera CDA).

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `gdpr_erasure_request_id` | FK → `gdpr_erasure_requests.id` | Nessun `ondelete='CASCADE'` (rimosso deliberatamente: un cascade automatico lascerebbe i file fisici orfani su disco) |
| `uploaded_by_id` | FK → `users.id` | |
| `original_filename` | `String(255)` | |
| `stored_filename` | `String(255)` | Nome su disco, con prefisso timestamp + suffisso anti-collisione |
| `mime_type` | `String(100)`, nullable | |
| `file_size` | `Integer`, nullable | |
| `created_at` | `DateTime` | |

---

## Tabelle log e sicurezza

### `badge_scan_logs`
Registro delle scansioni QR badge da parte dello staff (es. per verifica identità o check-in). Vedi codice per dettagli sull'uso puntuale.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `staff_user_id` | FK → `users.id` | Chi ha effettuato la scansione |
| `scanned_user_id` | FK → `users.id` | Utente scansionato |
| `id_member` | `String(20)` | Snapshot dell'`id_member` al momento della scansione |
| `scanned_at` | `DateTime` | |
| `ip_address` | `String(45)` | |

### `system_logs`
Log generico delle azioni amministrative/staff sul sistema, con riferimento polimorfico a un'entità target.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `staff_id` | FK → `users.id` nullable | Autore dell'azione |
| `action` | `String(64)` | Slug azione |
| `target_type` | `String(32)` | Tipo dell'entità coinvolta (riferimento non-FK, il tipo varia) |
| `target_id` | `Integer` | ID dell'entità coinvolta |
| `target_label` | `String(255)` | Etichetta leggibile snapshot |
| `details` | `Text` | |
| `ip_address` | `String(45)` | |
| `created_at` | `DateTime` | |

---

## Tabelle location e camere

### `locations`
Strutture dove si svolgono gli eventi.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `name` | `String(128)` | |
| `address`, `city`, `province`, `zipcode`, `country` | `String` | |
| `website`, `phone`, `email`, `booking_email` | `String` | |
| `map_query` | `String(255)` | Query Google Maps (sovrascrive indirizzo se presente) |
| `tourist_tax_per_person_per_night` | `Float` nullable | Imposta di soggiorno, usata nei calcoli/riepiloghi camere |

### `location_room_pools`
Pool di plafond condiviso tra più tipologie di camera della stessa location (es. camere fisicamente intercambiabili gestite come un unico contingente).

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `location_id` | FK → `locations.id` | |
| `name` | `String(128)` | |

### `location_rooms`
Tipologie di camera disponibili nella struttura.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `location_id` | FK → `locations.id` | |
| `price_per_night` | `Float` | |
| `max_guests` | `Integer` | |
| `display_order` | `Integer` | |
| `pool_id` | FK → `location_room_pools.id` nullable | Se impostato, la camera condivide il plafond del pool invece di un contingente proprio |

### `location_rooms_translations`
| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `room_id` | FK → `location_rooms.id` | |
| `lang` | `String(5)` | |
| `name` | `String(128)` | |
| `description` | `Text` | |
*(unique su `room_id` + `lang`)*

---

## Tabelle eventi

### `badge_templates`
Template visivo assegnabile ai badge (personale, fursuit, fursuit extra) di un evento o di un biglietto specifico.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `name` | `String(100)` | |
| `description` | `Text` | |
| `is_active` | `Boolean` | |
| `user_selectable` | `Boolean` | Se l'utente può scegliere questo template quando l'evento lo consente |
| `layout_json` | `Text` | Layout serializzato degli elementi grafici del badge |
| `background_image`, `overlay_image` | `String(256)` | File immagine template |
| `created_at` | `DateTime` | |

### `events`

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `cover_image` | `String(128)` | Nome file in `static/uploads/events/<id>/` |
| `start_date`, `end_date` | `DateTime` | |
| `publication_date` | `DateTime` | Data di visibilità pubblica |
| `is_active` | `Boolean` | Abilita vendite |
| `is_visible` | `Boolean` | Visibile nel catalogo |
| `requires_approval` | `Boolean` | Iscrizione richiede approvazione admin |
| `enable_stripe`, `enable_paypal`, `enable_wire` | `Boolean` | Metodi di pagamento abilitati |
| `room_booking` | `Boolean` | Prenotazione camere disponibile |
| `room_booking_default_yes` | `Boolean` | Camera pre-selezionata nel carrello |
| `booking_mode` | `String(20)` | `disabled`, `internal`, `external_email`, `external_link` |
| `booking_engine_url` | `String(255)` | URL motore esterno (se `external_link`) |
| `booking_coupon` | `String(50)` | Codice coupon hotel da mostrare all'utente |
| `badge_lock_date` | `DateTime` | Data oltre cui i badge non sono più modificabili (default: `start_date`) |
| `badge_template_personal_id` | FK → `badge_templates.id` nullable | Template badge personale predefinito |
| `badge_template_fursuit_id` | FK → `badge_templates.id` nullable | Template badge fursuit predefinito |
| `badge_template_fursuit_extra_id` | FK → `badge_templates.id` nullable | Template badge fursuit "extra" predefinito |
| `badge_extra_cost` | `Float` | Sovrapprezzo per badge fursuit extra |
| `badge_user_can_choose_template` | `Boolean` | Se l'utente può scegliere il template badge tra quelli disponibili |
| `max_participants` | `Integer` | 0 = illimitato |
| `low_availability_threshold` | `Integer` | Soglia "pochi posti" per avvisi UI |
| `location_id` | FK → `locations.id` | |
| `enable_gadgets`, `enable_options` | `Boolean` | |
| `schedule_visibility` | `String(20)` | Visibilità del programma evento: `hidden` / vedi codice per gli altri valori |
| `schedule_visible_from` | `DateTime` nullable | Data da cui il programma diventa visibile, se non `hidden` |

### `event_translations`
*(unique su `event_id` + `lang`)*

| Colonna | Tipo |
|---------|------|
| `event_id` | FK → `events.id` |
| `lang` | `String(5)` |
| `name` | `String(128)` |
| `description` | `Text` |

### `event_tickets`
Tipologie di biglietto per l'evento (General, VIP, Early Access, ecc.).

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `event_id` | FK → `events.id` | |
| `variant_options` | `String(255)` | Varianti disponibili (es. `S,M,L,XL`) |
| `max_quantity` | `Integer` | 0 = illimitato |
| `quantity_sold` | `Integer` | Contatore vendite |
| `low_availability_threshold` | `Integer` | |
| `price` | `Float` | |
| `available_from`, `available_to` | `DateTime` | Finestra di vendita |
| `is_active` | `Boolean` | |
| `display_order` | `Integer` | |
| `badge_template_id` | FK → `badge_templates.id` nullable | Sovrascrive il template badge di default dell'evento per questo biglietto |

### `event_tickets_translations`
*(unique su `ticket_id` + `lang`)*

### `event_gadgets`
Gadget legacy abbinati a un singolo evento (catalogo per-evento, precedente al catalogo globale `gadgets`). Restano in uso in parallelo al nuovo sistema.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `event_id` | FK → `events.id` | |
| `price` | `Float` | Prezzo base (override possibile per variante) |
| `quantity` | `Integer` | Disponibilità totale |
| `image` | `String(128)` | |
| `is_active`, `is_visible` | `Boolean` | |
| `display_order` | `Integer` | |

### `event_gadget_variants`
Varianti di un gadget legacy per-evento (taglia, colore, ecc.).

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `gadget_id` | FK → `event_gadgets.id` | |
| `name` | `String(64)` | |
| `price_override` | `Float` nullable | Se NULL usa il prezzo del gadget padre |
| `quantity` | `Integer` | |
| `image` | `String(128)` | |
| `is_active` | `Boolean` | |
| `display_order` | `Integer` | |

### `event_gadgets_translations`
*(unique su `gadget_id` + `lang`)*

### `event_options`
Opzioni extra acquistabili (pacchetto foto, accesso lounge, ecc.).

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `event_id` | FK → `events.id` | |
| `price` | `Float` | |
| `add_by_default` | `Boolean` | Pre-selezionata nel carrello |
| `is_forced` | `Boolean` | Non rimuovibile dall'utente |
| `is_active`, `is_visible` | `Boolean` | |
| `display_order` | `Integer` | |
| `runts_line_id` | FK → `runts_model_d_lines.id` nullable | Classificazione lato entrata per la rendicontazione RUNTS (Modello D) |

### `event_options_translations`
*(unique su `option_id` + `lang`)* - include anche `removal_warning` (testo di avviso se l'utente prova a rimuovere l'opzione).

### `event_room_availability`
Disponibilità di ogni tipo di camera per ogni evento.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `event_id` | FK → `events.id` | |
| `room_id` | FK → `location_rooms.id` | |
| `quantity_total` | `Integer` | Camere messe a disposizione per l'evento |
| `quantity_booked` | `Integer` | Camere prenotate (include lock temporanei) |

### `event_room_pool_availability`
Plafond condiviso per evento di un `location_room_pool` - `quantity_booked` è la somma delle prenotazioni di tutte le tipologie di camera che appartengono al pool.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `event_id` | FK → `events.id` | |
| `pool_id` | FK → `location_room_pools.id` | |
| `quantity_total` | `Integer` | |
| `quantity_booked` | `Integer` | |

### `event_badges`
Badge fisico/digitale dell'associato per l'evento.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `event_id` | FK → `events.id` | |
| `user_id` | FK → `users.id` | |
| `is_fursuit` | `Boolean` | Badge fursuit o personale |
| `field_1` | `String(64)` | Fursona / Nome fursuit |
| `field_2` | `String(64)` | Nome reale / Specie |
| `field_3` | `String(64)` | Wearer (proprietario della fursuit) |
| `field_4` | `String(64)` | Extra |
| `image` | `String(128)` | File badge generato |
| `snapshot_image` | `String(256)` nullable | PNG renderizzato post-evento, percorso relativo a `/static/` |
| `template_id` | FK → `badge_templates.id` nullable | Template usato per generare il badge |
| `is_printed` | `Boolean` | Segnalato come stampato dallo staff |
| `created_at` | `DateTime` | |

---

## Tabelle staff evento

### `event_staff_groups`
Gruppi di staff di un evento, usati per la Hall of Fame pubblica (sostituiscono la visualizzazione basata sui ruoli ACL utente).

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `event_id` | FK → `events.id` | |
| `name` | `String(100)` | |
| `position` | `Integer` | Ordine di visualizzazione |

### `event_staff_group_translations`
| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `group_id` | FK → `event_staff_groups.id` | |
| `lang` | `String(5)` | |
| `name` | `String(100)` | |
*(unique su `group_id` + `lang`)*

### `event_staff_members`
Membro di un gruppo staff, con eventuale titolo da leader.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `group_id` | FK → `event_staff_groups.id` | |
| `user_id` | FK → `users.id` | |
| `is_leader` | `Boolean` | |
| `leader_title` | `String(100)` nullable | Titolo mostrato se `is_leader` |
*(unique su `group_id` + `user_id`)*

### `event_staff_member_translations`
| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `member_id` | FK → `event_staff_members.id` | |
| `lang` | `String(5)` | |
| `leader_title` | `String(100)` nullable | |
*(unique su `member_id` + `lang`)*

---

## Tabelle catalogo gadget

Catalogo globale di gadget, slegato dai singoli eventi (in aggiunta al più vecchio `event_gadgets` per-evento). `gadget_type` distingue `ticket_only` (solo bundle biglietto), `shop_only` (solo shop), `both`. `shop_visibility`/`ticket_availability` determinano se il gadget è disponibile per tutti gli eventi/biglietti o solo per alcuni tramite le tabelle di collegamento sotto.

### `gadgets`

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `gadget_type` | `String(20)` | `ticket_only` / `shop_only` / `both` |
| `shop_visibility` | `String(20)` | `all_events` / `specific_events` |
| `ticket_availability` | `String(20)` | `all_tickets` / `specific_tickets` |
| `price` | `Float` | Prezzo base (override possibile per variante/evento) |
| `image` | `String(128)` | |
| `is_active`, `is_visible` | `Boolean` | |
| `add_to_all_tickets` | `Boolean` | Bundle automatico su tutti i biglietti |
| `display_order` | `Integer` | |
| `runts_line_id` | FK → `runts_model_d_lines.id` nullable | Classificazione lato entrata per la rendicontazione RUNTS |

### `gadget_translations`
*(unique su `gadget_id` + `lang`)*

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `gadget_id` | FK → `gadgets.id` (`ondelete='CASCADE'`) | |
| `lang` | `String(5)` | |
| `name` | `String(128)` | |
| `description` | `Text` | |
| `variant_label` | `String(100)` | Etichetta del tipo di variante (es. "Taglia") |

### `gadget_variants`
Varianti del gadget globale (taglia, colore, ecc.).

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `gadget_id` | FK → `gadgets.id` (`ondelete='CASCADE'`) | |
| `name` | `String(64)` | |
| `price_override` | `Float` nullable | Se NULL usa il prezzo del gadget padre |
| `quantity` | `Integer` | |
| `image` | `String(128)` | |
| `is_active` | `Boolean` | |
| `display_order` | `Integer` | |

### `event_shop_gadgets`
Collegamento gadget globale ↔ evento specifico per la vendita nello shop di quell'evento.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `event_id` | FK → `events.id` (`ondelete='CASCADE'`) | |
| `gadget_id` | FK → `gadgets.id` (`ondelete='CASCADE'`) | |
| `quantity_available` | `Integer` | |
| `price_override` | `Float` nullable | Sovrascrive il prezzo del gadget per questo evento |
| `is_active` | `Boolean` | |
| `display_order` | `Integer` | |
*(unique su `event_id` + `gadget_id`)*

### `ticket_included_gadgets`
Gadget globale incluso in bundle con un biglietto (non fatturato separatamente in ricevuta).

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `ticket_id` | FK → `event_tickets.id` (`ondelete='CASCADE'`) | |
| `gadget_id` | FK → `gadgets.id` (`ondelete='CASCADE'`) | |
| `quantity` | `Integer` | |
| `display_order` | `Integer` | |
*(unique su `ticket_id` + `gadget_id`)*

### `order_gadget_distributions`
Tracciamento della consegna fisica del gadget al check-in/evento.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `order_id` | FK → `orders.id` (`ondelete='CASCADE'`) | |
| `gadget_id` | FK → `gadgets.id` | |
| `variant_id` | FK → `gadget_variants.id` nullable | |
| `quantity_distributed` | `Integer` | |
| `distributed_at` | `DateTime` | |
| `distributed_by_id` | FK → `users.id` nullable | Staff che ha effettuato la consegna |

---

## Tabelle carrello

### `carts`
Carrello temporaneo in fase di acquisto. Uno per utente per evento (applicativo: i blueprint fanno sempre lookup-or-create per `user_id`+`event_id`, non c'è un `UniqueConstraint` DB su questa coppia).

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `user_id` | FK → `users.id` | |
| `event_id` | FK → `events.id` | |
| `coupon_id` | FK → `coupons.id` nullable | Coupon applicato |
| `abandoned_reminder_sent` | `Boolean` | Cron: reminder carrello abbandonato già inviato |
| `low_stock_warned` | `Boolean` | Cron: avviso "disponibilità in esaurimento" già inviato |
| `sold_out_warned` | `Boolean` | Cron: avviso "disponibilità esaurita" già inviato |
| `created_at`, `updated_at` | `DateTime` | |

### `cart_items`
Voci del carrello. `item_type` determina quale FK è valorizzata.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `cart_id` | FK → `carts.id` | |
| `item_type` | `String(20)` | `ticket`, `gadget`, `variant`, `option`, `membership`, `room`, `extra_badge_fee` |
| `ticket_id` | FK → `event_tickets.id` nullable | |
| `gadget_id` | FK → `gadgets.id` nullable | |
| `variant_id` | FK → `gadget_variants.id` nullable | |
| `option_id` | FK → `event_options.id` nullable | |
| `is_ticket_bundle` | `Boolean` | `True` quando il gadget è auto-aggiunto come bundle del biglietto: non rimovibile manualmente, escluso dalla ricevuta |
| `quantity` | `Integer` | |
| `unit_price` | `Float` | Prezzo al momento dell'aggiunta (snapshot) |
| `details` | `Text` | JSON con dati aggiuntivi (es. taglia biglietto, dati camera) |

---

## Tabelle ordini e pagamenti

### `orders`
Ordine finalizzato. Può formare una coppia padre/figlio nel flusso `MEMBERSHIP_PAYMENT_FLOW=sequential`.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `order_uid` | `String(36)` unique | 8 caratteri maiuscoli+cifre - usato su stampe e bonifici |
| `user_id` | FK → `users.id` | |
| `event_id` | FK → `events.id` nullable | NULL per ordini solo-quota-associativa |
| `linked_order_id` | FK → `orders.id` nullable | Auto-referenziale: collega ordine figlio (membership) al padre (evento), acquistati insieme nello stesso checkout |
| `cascade_parent_id` | FK → `orders.id` nullable | Auto-referenziale: traccia "questo ordine è stato auto-cancellato perché è stato cancellato quest'altro" anche quando i due non condividevano un `order_path` (es. camera indipendente cancellata insieme a un biglietto). Mai popolato per backfill, solo per nuove auto-cancellazioni |
| `order_path` | `String(255)` index nullable | Vedi codice per dettagli |
| `status` | `String(20)` | Vedi sotto |
| `order_kind` | `String(20)` | `standard` di default; `room_stay`/`room_date_change`/`room_type_change` per ordini "partita di giro"/conguaglio camere che non rappresentano un biglietto/incasso dell'associazione e vanno sempre esclusi dai controlli "ha un biglietto pagato" e dai report economici; `ticket_tier_change` per il conguaglio di un upgrade di tier biglietto (vedi `order_modification_requests`), collegato al biglietto tramite `linked_order_id`, esso sì un incasso reale dell'associazione (ha una propria Receipt); `extra_badge_fee` per l'acquisto post-vendita di badge extra |
| `payment_method` | `String(50)` | `Stripe`, `PayPal`, `Bonifico` |
| `total_amount` | `Float` | Totale al momento della finalizzazione (snapshot) |
| `coupon_id` | FK → `coupons.id` nullable | |
| `discount_amount` | `Float` | Sconto applicato |
| `credit_applied` | `Float` | Importo di credito residuo (`CreditLedgerEntry`) usato per pagare questo ordine |
| `gateway_fee_amount` | `Float` nullable | Commissione gateway (Stripe/PayPal) totale, congelata al momento del pagamento - 0.0 se pagato senza gateway o non ancora pagato. Mai ricalcolata con impostazioni correnti in seguito |
| `gateway_fee_fixed_amount` | `Float` nullable | Quota fissa della commissione gateway, congelata separatamente dalla variabile (`gateway_fee_amount - gateway_fee_fixed_amount` = variabile) per il modello "fissa una tantum + variabile proporzionale" applicato alle riduzioni/rimborsi. Popolata solo per ordini pagati da un certo deploy in avanti, non retroattiva. Sempre 0.0 su un ordine figlio pagato nello stesso movimento gateway del padre (`is_unified_child=True` in `compute_gateway_fee_fixed_component`) - la quota vera resta solo sul padre (vedi `orders.linked_order_id` più sotto e nota in "Pattern rimborsi/credito residuo") |
| `gateway_fee_fixed_charged_at` | `DateTime` nullable | Valorizzato da `_draw_from_wallet` la prima volta che la quota fissa di questo ordine viene effettivamente recuperata su un rimborso - impedisce che la stessa quota fissa (una per movimento gateway, non per ordine) venga scalata due volte se più prelievi/rimborsi toccano origini collegate allo stesso ordine (o al suo padre, vedi sopra) |
| `refund_iban`, `refund_iban_holder` | `String` nullable | Snapshot dell'IBAN scelto per il rimborso, preso al momento della richiesta di annullamento |
| `refund_method` | `String(10)` nullable | `iban` / `paypal`, snapshot alla richiesta di annullamento |
| `refund_paypal_email` | `String(120)` nullable | Snapshot dell'email PayPal per il rimborso |
| `checked_in_by` | FK → `users.id` nullable | Staff che ha eseguito il check-in |
| `checked_in_at` | `DateTime` nullable | |
| `checkin_notes` | `Text` | |
| `identity_verified_at_event` | `Boolean` | Identità verificata di persona all'evento |
| `identity_verified_at_event_date` | `DateTime` nullable | |
| `identity_verified_by_id` | FK → `users.id` nullable | Staff che ha verificato l'identità |
| `admin_notes` | `Text` | Note interne staff |
| `cancellation_reason` | `Text` | |
| `room_locked_until` | `DateTime` nullable | Scadenza del lock temporaneo della camera |
| `payment_reminder_count` | `Integer` | Cron: numero reminder pagamento inviati |
| `room_reminder_count` | `Integer` | Cron: numero reminder camera inviati |
| `gateway_session_created` | `Boolean` | Sessione Stripe/PayPal già aperta |
| `created_at`, `updated_at` | `DateTime` | |

**Valori di `status`:**

| Valore | Significato |
|--------|-------------|
| `pending_membership` | In attesa validazione quota associativa (flusso sequential) |
| `pending_approval` | In attesa approvazione admin (evento con `requires_approval=True`) |
| `pending_payment` | In attesa di pagamento |
| `paid` | Confermato e pagato |
| `pending_cancellation` | Richiesta di annullamento in corso (self-service, entro la finestra consentita) |
| `waiting_list` | In lista d'attesa (evento sold out) |
| `cancelled` | Annullato |
| `rejected` | Rifiutato dall'admin |

### `order_items`
Voci snapshot dell'ordine. Immutabili dopo la creazione.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `order_id` | FK → `orders.id` | |
| `ticket_id` | FK → `event_tickets.id` nullable | Per lookup check-in |
| `gadget_id` | FK → `gadgets.id` nullable | |
| `variant_id` | FK → `gadget_variants.id` nullable | |
| `option_id` | FK → `event_options.id` nullable | |
| `item_type` | `String(20)` nullable | `ticket`/`gadget`/`bundle_gadget`/`variant`/`option`/`membership`/`donation`/`room`/`extra_badge_fee`/`bartoken`/`tier_change_fee`, usato per la rendicontazione RUNTS. Nullable per compatibilità con ordini storici pre-migrazione |
| `is_ticket_bundle` | `Boolean` | `True` per gadget auto-aggiunti come bundle biglietto: esclusi dalla ricevuta fiscale |
| `description` | `String(255)` | Testo libero snapshot (nome prodotto al momento dell'acquisto) |
| `quantity` | `Integer` | |
| `unit_price` | `Float` | |
| `details` | `Text` | JSON con dati aggiuntivi |

### `order_modification_requests`
Richiesta di modifica post-acquisto su un biglietto già pagato: cambio tier (`change_kind='ticket_tier'`), disattivazione opzione (`'option_toggle'`) o riduzione quantità gadget (`'gadget_quantity'`). Iniziata dall'utente (in coda staff, se richiesto dalle impostazioni evento) o direttamente dallo staff (`executed_by_staff=True` in `request_tier_change`/`request_option_removal`/`request_gadget_quantity_reduction`, che salta la coda ma mai i vincoli di dominio come evento passato/check-in già avvenuto). Vedi `app/ticket_modification_service.py`.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `order_id` | FK → `orders.id` | L'ordine BIGLIETTO originale (mai il conguaglio) |
| `change_kind` | `String(20)` | `ticket_tier` / `option_toggle` / `gadget_quantity` |
| `order_item_id` | FK → `order_items.id` nullable | La riga biglietto/opzione/gadget modificata |
| `from_ticket_id`, `to_ticket_id` | FK → `event_tickets.id` nullable | Solo per `ticket_tier` |
| `option_id` | FK → `event_options.id` nullable | Solo per `option_toggle` |
| `gadget_id`, `variant_id` | FK nullable | Solo per `gadget_quantity` |
| `quantity_from`, `quantity_to` | `Integer` nullable | Solo per `gadget_quantity` |
| `change_type` | `String(10)` nullable | `upgrade`/`downgrade`, solo per `ticket_tier` |
| `amount_difference` | `Float` | Positivo = da pagare (upgrade), negativo = credito (downgrade/riduzione) |
| `status` | `String(30)` | `pending_staff_approval` → (`pending_payment` solo se upgrade non coperto per intero da credito) → `executed`/`rejected`/`cancelled` |
| `related_order_id` | FK → `orders.id` nullable | Ordine di conguaglio (`order_kind='ticket_tier_change'`), creato solo per un upgrade non interamente coperto da credito residuo |
| `requested_at`, `decided_at` | `DateTime` | |
| `decided_by_id` | FK → `users.id` nullable | Popolato anche per `executed_by_staff=True` (azione diretta staff) |
| `staff_note` | `Text` nullable | |

Un **downgrade** (`change_type='downgrade'`) muta subito `order_item.ticket_id`/`description` (mai `order_item.unit_price`, valore fiscale storico) tramite `_apply_tier_change` e genera credito residuo (`CreditLedgerEntry`, `entry_type='ticket_downgrade'`) - **tranne** quando il tier di partenza era stato raggiunto da un upgrade PAGATO ancora attivo: in quel caso il conguaglio superato viene cancellato automaticamente al suo posto (`cancel_order_cascade`, invece di generare un credito separato) - evita il doppio accredito qualunque sia stata la composizione del pagamento originale (cassa, credito residuo preesistente, o un mix, fix 2026-08-30). La ricevuta viva dell'ordine biglietto non viene mai riemessa per un downgrade.

### `event_ticket_settings`
Impostazioni evento (1:1 con `events`) che governano i flussi di modifica biglietto post-acquisto sopra descritti, gestite da `app/ticket_modification_service.py`. Stesso pattern 1:1 di `EventRoomSettings` lato camere (vedi `README-STANZE.md`).

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `event_id` | FK → `events.id` unique | |
| `ticket_upgrade_enabled` | `Boolean` default `True` | |
| `ticket_downgrade_enabled` | `Boolean` default `False` | |
| `ticket_upgrade_requires_approval` | `Boolean` default `False` | |
| `ticket_downgrade_requires_approval` | `Boolean` default `True` | |
| `option_reduction_enabled` | `Boolean` default `True` | Fase 2 (spec 2026-08-26) |
| `option_reduction_requires_approval` | `Boolean` default `True` | |
| `gadget_reduction_enabled` | `Boolean` default `True` | |
| `gadget_reduction_requires_approval` | `Boolean` default `True` | |
| `gadget_addon_warning_days` | `Integer` nullable | |
| `post_purchase_modification_window_days` | `Integer` default `15` | Giorni dal pagamento (o dall'ultima modifica) oltre i quali downgrade/riduzione non sono più richiedibili - stessa soglia di default usata per l'analogo concetto camere (`EventRoomSettings.post_purchase_modification_window_days`) |
| `created_at`, `updated_at` | `DateTime` | |

### `order_rooms`
Dettagli della prenotazione camera abbinata all'ordine (1:1 con `orders`). Usata per i booking mode `external_email`/`external_link`; per `internal` la gestione avanzata usa invece `event_rooms`.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `order_id` | FK → `orders.id` | |
| `room_id` | FK → `location_rooms.id` | |
| `room_name_snapshot` | `String(128)` | Nome camera al momento della prenotazione |
| `check_in`, `check_out` | `Date` | |
| `nights` | `Integer` | |
| `guests` | `Integer` | |
| `total_price` | `Float` | |

### `receipts`
Ricevuta fiscale. Generata una sola volta da `_finalize_successful_payment()` e mai ricalcolata. I dati dell'emittente sono congelati nel JSON `issuer_data` per preservare la correttezza storica.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `order_id` | FK → `orders.id` unique | |
| `number` | `Integer` | Numero progressivo nell'anno |
| `year` | `Integer` | |
| `full_number` | `String(20)` unique | Es. `2026/0042` |
| `issuer_data` | `Text` | JSON con dati emittente (nome, CF, indirizzo, ecc.) congelati all'emissione |
| `user_name`, `user_surname`, `user_address`, `user_city`, `user_province`, `user_zip`, `user_country`, `user_fiscal_code` | `String` | Dati destinatario congelati all'emissione |
| `payment_method` | `String(50)` | |
| `transaction_code` | `String(255)` | ID transazione gateway |
| `payment_date` | `DateTime` | |
| `items_snapshot` | `Text` | JSON array delle voci (descrizione, qty, prezzo) |
| `total_amount` | `Float` | |
| `is_void` | `Boolean` | Ricevuta annullata |
| `void_reason` | `Text` | |
| `void_date` | `DateTime` | |

### `coupons`

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `code` | `String(20)` unique index | Codice inserito dall'utente |
| `event_id` | FK → `events.id` nullable | Se NULL vale per tutti gli eventi |
| `coupon_type` | `String(20)` | `generic`, `ticket`, `gadget`, `option` |
| `discount_type` | `String(10)` | `percent` o `fixed` |
| `discount_value` | `Float` | |
| `target_ticket_id` | FK → `event_tickets.id` nullable | Target per tipo `ticket` |
| `target_gadget_id` | FK → `gadgets.id` nullable | Target per tipo `gadget` (catalogo globale) |
| `target_option_id` | FK → `event_options.id` nullable | Target per tipo `option` |
| `target_price_override` | `Float` nullable | Prezzo fisso da applicare all'elemento target |
| `valid_from`, `valid_to` | `DateTime` nullable | Finestra di validità |
| `max_uses` | `Integer` | 0 = illimitato |
| `current_uses` | `Integer` | Contatore utilizzi |
| `target_user_id` | FK → `users.id` nullable | Coupon nominale (solo per quell'utente) |
| `is_active` | `Boolean` | |

---

## Tabelle gestione camere avanzata

Sistema di gestione camere per eventi con `booking_mode = 'internal'`, alternativo/complementare a `order_rooms`: la camera (`EventRoom`) vive oltre il singolo `Order` che l'ha originata e supporta occupanti multipli, cambio proprietario, rinomina, modifica date/tipologia con eventuale conguaglio economico.

### `event_room_settings`
Impostazioni di gestione camere per evento (invio struttura, soglie di modifica). Creata solo per eventi con booking mode `internal` che attivano questo modulo.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `event_id` | FK → `events.id` unique | |
| `location_send_mode` | `String(20)` nullable | `None` (solo invio manuale) / `immediate` / `batch_count` / `interval_days` |
| `location_send_batch_count` | `Integer` nullable | |
| `location_send_interval_days` | `Integer` nullable | |
| `location_send_interval_start_date` | `Date` nullable | |
| `last_batch_sent_at` | `DateTime` nullable | |
| `modification_threshold_days` | `Integer` | Quando mancano meno di N giorni all'evento, tutto il pending viene inviato comunque (rete di sicurezza indipendente da `location_send_mode`) |
| `room_reminder_days_1`, `room_reminder_days_2`, `room_reminder_days_3` | `Integer` | Giorni prima dell'evento per i reminder camera |
| `transfer_requires_staff`, `cancellation_requires_staff`, `date_change_requires_staff`, `type_change_requires_staff` | `Boolean` | Se l'operazione richiede approvazione staff |
| `transfer_enabled_for_users`, `cancellation_enabled_for_users`, `date_change_enabled_for_users`, `type_change_enabled_for_users` | `Boolean` | Se `False`, l'operazione self-service è disattivata per gli utenti (lo staff può comunque gestirla dagli strumenti admin) |
| `created_at`, `updated_at` | `DateTime` | |

### `event_rooms`
Camera gestita per un evento in modalità `internal`. Sostituisce `order_rooms` come entità di gestione per questa modalità.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `event_id` | FK → `events.id` | |
| `location_room_id` | FK → `location_rooms.id` | |
| `room_type_name_snapshot` | `String(128)` | Nome tipologia camera snapshot |
| `custom_name` | `String(128)` nullable | Nome personalizzato dato dal proprietario |
| `owner_user_id` | FK → `users.id` | Proprietario corrente |
| `check_in`, `check_out` | `Date` | |
| `capacity` | `Integer` | |
| `join_mode` | `String(10)` | `private` di default - controlla come altri utenti possono unirsi |
| `location_send_status` | `String(10)` | `pending` di default - stato invio dati alla struttura |
| `location_sent_at` | `DateTime` nullable | |
| `hide_from_list` | `Boolean` | |
| `hide_dates` | `Boolean` | |
| `self_service_locked` | `Boolean` | Blocca temporaneamente le operazioni self-service sulla camera |
| `reminder_count` | `Integer` | |
| `status` | `String(10)` | `active` di default |
| `purchase_order_id` | FK → `orders.id` unique nullable | Ordine che ha originato la camera |
| `created_at`, `updated_at` | `DateTime` | |

### `event_room_occupants`
Occupante di una camera gestita (proprietario o ospite). `status='removed'` storicizza sempre la riga (uscita volontaria o rimozione dal proprietario), mai cancellata. Un utente rimosso e re-invitato nella stessa camera riattiva la riga esistente.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `event_room_id` | FK → `event_rooms.id` | |
| `user_id` | FK → `users.id` | |
| `role` | `String(10)` | `owner` / altro (vedi codice) |
| `status` | `String(20)` | `active` / `pending_confirmation` / `removed` |
| `joined_at` | `DateTime` nullable | |
| `created_at` | `DateTime` | |
*(unique su `event_room_id` + `user_id`)*

### `room_invitations`
Invito privato (proprietario → utente) o richiesta pubblica (utente → proprietario) di adesione a una camera. Chi deve approvare si deduce da `kind`: per `invite` approva il candidato, per `request` approva il proprietario.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `event_room_id` | FK → `event_rooms.id` | |
| `kind` | `String(10)` | `invite` / `request` |
| `candidate_user_id` | FK → `users.id` | |
| `status` | `String(10)` | `pending` di default |
| `decided_at` | `DateTime` nullable | |
| `created_at` | `DateTime` | |

### `room_ownership_transfers`
Richiesta di trasferimento proprietà di una camera gestita a un altro utente.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `event_room_id` | FK → `event_rooms.id` | |
| `from_user_id`, `to_user_id` | FK → `users.id` | |
| `status` | `String(30)` | `pending_target_confirmation` di default |
| `target_confirmed_at` | `DateTime` nullable | |
| `staff_decision_by_user_id` | FK → `users.id` nullable | |
| `staff_decision_at` | `DateTime` nullable | |
| `staff_decision_reason` | `Text` nullable | |
| `created_at` | `DateTime` | |

### `room_cancellation_requests`
Richiesta di cancellazione/rimborso di una camera gestita. L'esecuzione effettiva del rimborso monetario resta un'azione amministrativa separata, non modellata qui.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `event_room_id` | FK → `event_rooms.id` | |
| `requester_user_id` | FK → `users.id` | |
| `status` | `String(30)` | `pending_staff_approval` di default |
| `staff_decision_by_user_id` | FK → `users.id` nullable | |
| `staff_decision_at` | `DateTime` nullable | |
| `staff_decision_reason` | `Text` nullable | |
| `created_at` | `DateTime` | |

### `room_date_change_requests`
Richiesta di modifica date (estensione o riduzione) di una camera gestita, con eventuale conguaglio economico. Una riduzione applicata genera credito residuo (`CreditLedgerEntry`, `entry_type='room_reduction'`).

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `event_room_id` | FK → `event_rooms.id` | |
| `requester_user_id` | FK → `users.id` | |
| `change_type` | `String(10)` | Vedi codice |
| `requested_check_in`, `requested_check_out` | `Date` | |
| `amount_difference` | `Float` | Conguaglio economico (positivo = da pagare, negativo = da rimborsare) |
| `requested_payment_method` | `String(20)` nullable | |
| `status` | `String(30)` | `pending_staff_approval` → (`pending_payment` solo se aumento) → `executed`/`rejected`/`cancelled` |
| `related_order_id` | FK → `orders.id` nullable | Ordine di conguaglio, se il cambio richiede un pagamento aggiuntivo |
| `staff_decision_by_user_id` | FK → `users.id` nullable | |
| `staff_decision_at` | `DateTime` nullable | |
| `staff_decision_reason` | `Text` nullable | |
| `refund_confirmed_at` | `DateTime` nullable | Solo storico pre-cutover al registro credito a saldo unico - non più scritto da nuove conferme |
| `refund_confirmed_by_user_id` | FK → `users.id` nullable | Idem |
| `refund_note` | `Text` nullable | Idem |
| `created_at`, `decided_at` | `DateTime` | |

### `room_type_change_requests`
Richiesta di cambio tipologia (posti letto) di una camera gestita, con eventuale conguaglio economico. Stesso ciclo di vita di `room_date_change_requests`: una riduzione va direttamente a `executed` e genera credito residuo (`entry_type='room_reduction'`).

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `event_room_id` | FK → `event_rooms.id` | |
| `requester_user_id` | FK → `users.id` | |
| `change_type` | `String(10)` | Vedi codice |
| `new_location_room_id` | FK → `location_rooms.id` | |
| `new_room_name_snapshot` | `String(128)` | |
| `new_capacity` | `Integer` | |
| `amount_difference` | `Float` | |
| `requested_payment_method` | `String(20)` nullable | |
| `status` | `String(30)` | `pending_staff_approval` → (`pending_payment` solo se aumento) → `executed`/`rejected`/`cancelled` |
| `related_order_id` | FK → `orders.id` nullable | |
| `staff_decision_by_user_id` | FK → `users.id` nullable | |
| `staff_decision_at` | `DateTime` nullable | |
| `staff_decision_reason` | `Text` nullable | |
| `refund_confirmed_at`, `refund_confirmed_by_user_id`, `refund_note` | | Solo storico pre-cutover, vedi sopra |
| `created_at`, `decided_at` | `DateTime` | |

### `room_payments`
Ledger delle movimentazioni di "partita di giro" per le camere in modalità `internal`. Base per la marcatura "girato alla struttura" e per il report RUNTS.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `event_room_id` | FK → `event_rooms.id` | |
| `order_id` | FK → `orders.id` | |
| `location_id` | FK → `locations.id` | |
| `amount` | `Float` | |
| `kind` | `String(20)` | Vedi codice |
| `status` | `String(20)` | `da_girare` di default |
| `girato_at` | `DateTime` nullable | |
| `girato_reference` | `String(128)` nullable | |
| `girato_by_user_id` | FK → `users.id` nullable | |
| `created_at` | `DateTime` | |

---

## Tabelle rimborsi e credito

### `refund_records` (RIMOSSA)
Era il vecchio registro dei rimborsi fisici eseguiti dallo staff, usato **prima** del passaggio al registro credito a saldo unico (`credit_ledger_entries`). Il modello ORM `RefundRecord` **non esiste più**: è stato rimosso nel deploy "fee differita" del 09/08/2026 (migrazione `eb648ecf12df_auto_update_2026_08_09_16_40.py`, `drop_table('refund_records')`). Il report rimborsi in `admin/finance.py` non unisce più righe di questa tabella: legge solo `CreditLedgerEntry.query.filter_by(entry_type='cash_refund')`. In sviluppo lo storico pre-cutover era solo dati di prova (spec 2026-08-09), quindi non si è persa continuità reale. Questa sezione resta solo come nota storica, per capire i riferimenti residui nei commenti del codice - non fare più affidamento su questa tabella.

### `credit_ledger_entries`
Registro **append-only** del credito residuo di un utente: ogni evento che accredita o addebita credito è una riga (mai modificare/cancellare righe esistenti, ogni storno è una nuova riga di segno opposto). Il credito disponibile di un utente è la somma di `amount` per quell'utente.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `user_id` | FK → `users.id` | |
| `amount` | `Float` | Positivo = accredito, negativo = addebito |
| `entry_type` | `String(30)` | `order_cancelled`, `order_reverted`, `order_cancelled_reverted`, `order_reverted_reconsumed`, `room_reduction`, `consumption`, `revalidation_adjustment`, `cash_refund`, `migration_opening_balance`, `ticket_downgrade` (riduzione tier biglietto), `option_removed` (opzione disattivata), `gadget_quantity_reduced` (quantità gadget ridotta), `excess_credit_released` (credito prenotato non più dovuto, `release_excess_credit_applied`), `reduction_credit_reclaim` (quota di credito residuo consumata restituita da una riduzione parziale - `RECLAIM_ENTRY_TYPE`) |
| `related_order_id` | FK → `orders.id` nullable | |
| `related_request_type` | `String(20)` nullable | Riferimento polimorfico a una richiesta (es. camera), come `related_request_id` |
| `related_request_id` | `Integer` nullable | |
| `gross_remaining` | `Float` nullable | Solo su entry "origine" (`entry_type` `order_cancelled`/`room_reduction`): quota lorda di questa entry non ancora prelevata da `_draw_from_wallet`. Decresce ad ogni prelievo (consumo o rimborso), mai negativo |
| `fee_pct_pending` | `Float` nullable | Solo su entry "origine": percentuale di fee di incasso (IN) del gateway con cui è stato pagato l'ordine collegato, congelata al momento della creazione - usata da `_draw_from_wallet` per nettare la quota variabile ad ogni prelievo da questa origine |
| `origin_entry_id` | FK → `credit_ledger_entries.id` nullable (self-join) | Solo sulle righe di *prelievo* generate da `_draw_from_wallet` (`consumption`/`cash_refund`): punta all'entry "origine" da cui è stata attinta questa porzione. Righe di credito non tracciato (grandfathered pre-deploy) hanno questo campo NULL |
| `note` | `Text` nullable | |
| `method` | `String(20)` nullable | Popolato solo per `entry_type='cash_refund'` |
| `reference` | `String(128)` nullable | Popolato solo per `entry_type='cash_refund'` |
| `confirmed_by_user_id` | FK → `users.id` nullable | Popolato solo per `entry_type='cash_refund'` |
| `created_at` | `DateTime` | |
*(indice su `user_id` + `created_at`)*

### `refund_locks`
Stato dedicato - separato dal ledger - per proteggere il credito residuo di un utente mentre lo staff prepara/esegue un rimborso reale. Non è una entry del `credit_ledger_entries`: quel registro resta la sola fonte di verità per quanto è dovuto, questo modello risponde solo a "è in corso un blocco per questo utente, e chi lo detiene?".

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `user_id` | FK → `users.id` | |
| `locked_amount` | `Float` | |
| `locked_by_user_id` | FK → `users.id` | |
| `locked_at` | `DateTime` | |
| `status` | `String(20)` | `active` / `released` / `completed` |
| `released_by_user_id` | FK → `users.id` nullable | |
| `released_at` | `DateTime` nullable | |

---

## Tabelle domande volontari / dealer's den / panel

Tre form pubblici (volontari, professionisti/dealer's den, panel & intrattenimento) con struttura analoga: candidatura + note interne staff, più allegati per i volontari. `honeypot_value`/`ip_address` sono campi anti-spam.

### `volunteer_departments`
Dipartimenti/aree in cui un volontario può candidarsi.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `icon` | `String(10)` | Emoji |
| `slug` | `String(100)` unique | |
| `image_filename` | `String(255)` | |
| `is_active` | `Boolean` | |
| `display_order` | `Integer` | |

### `volunteer_departments_translations`
*(unique su `department_id` + `lang`)*

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `department_id` | FK → `volunteer_departments.id` | |
| `lang` | `String(5)` | |
| `name` | `String(100)` | |
| `description` | `Text` | |

### `volunteer_applications`
Candidatura volontario.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `first_name`, `last_name`, `nickname` | `String(100)` | |
| `email` | `String(255)` | |
| `telegram` | `String(100)` | |
| `languages` | `JSON` (default lista vuota) | |
| `has_experience` | `Boolean` | |
| `experience_description`, `about_me` | `Text` | |
| `status` | `String(30)` | `new` di default |
| `ip_address` | `String(45)` | |
| `honeypot_value` | `String(255)` | |
| `created_at`, `updated_at` | `DateTime` | |

### `volunteer_application_departments` *(tabella M:N)*
| Colonna | Note |
|---------|------|
| `application_id` | FK → `volunteer_applications.id` (`ondelete='CASCADE'`) |
| `department_id` | FK → `volunteer_departments.id` (`ondelete='CASCADE'`) |

### `volunteer_application_notes`
| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `application_id` | FK → `volunteer_applications.id` (`ondelete='CASCADE'`) | |
| `author_id` | FK → `users.id` | |
| `content` | `Text` | |
| `created_at` | `DateTime` | |

### `volunteer_application_attachments`
| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `application_id` | FK → `volunteer_applications.id` (`ondelete='CASCADE'`) | |
| `author_id` | FK → `users.id` | |
| `original_filename`, `stored_filename` | `String(255)` | |
| `mime_type` | `String(100)` | |
| `file_size` | `Integer` | |
| `created_at` | `DateTime` | |

### `dealer_applications`
Candidatura professionista/venditore per il Dealer's Den.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `first_name`, `last_name`, `nickname` | `String(100)` | |
| `email` | `String(255)` | |
| `phone` | `String(50)` | |
| `telegram` | `String(100)` | |
| `nationality` | `String(100)` | |
| `brand_name` | `String(200)` | |
| `activity_description` | `Text` | |
| `product_types` | `String(255)` | |
| `portfolio_url` | `Text` | |
| `second_person_name` | `String(200)` | |
| `attended_before` | `Boolean` | |
| `needs_power`, `needs_back_wall`, `needs_extra_space`, `needs_wifi` | `Boolean` | Requisiti logistici |
| `logistics_notes` | `Text` | |
| `status` | `String(30)` | `new` di default |
| `ip_address` | `String(45)` | |
| `honeypot_value` | `String(255)` | |
| `created_at`, `updated_at` | `DateTime` | |

### `dealer_application_notes`
| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `application_id` | FK → `dealer_applications.id` (`ondelete='CASCADE'`) | |
| `author_id` | FK → `users.id` | |
| `content` | `Text` | |
| `created_at` | `DateTime` | |

### `panel_applications`
Candidatura panel/intrattenimento.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `first_name`, `last_name`, `nickname` | `String(100)` | |
| `email` | `String(255)` | |
| `phone` | `String(50)` | |
| `panel_title` | `String(300)` | |
| `description` | `Text` | |
| `category` | `String(100)` | |
| `language` | `String(20)` | |
| `estimated_duration` | `String(50)` | |
| `max_participants` | `String(50)` | |
| `panel_hosts`, `equipment_needed`, `additional_notes` | `Text` | |
| `has_prior_experience` | `Boolean` | |
| `prior_experience_description` | `Text` | |
| `status` | `String(30)` | `new` di default |
| `ip_address` | `String(45)` | |
| `honeypot_value` | `String(255)` | |
| `created_at`, `updated_at` | `DateTime` | |

### `panel_application_notes`
| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `application_id` | FK → `panel_applications.id` (`ondelete='CASCADE'`) | |
| `author_id` | FK → `users.id` | |
| `content` | `Text` | |
| `created_at` | `DateTime` | |

### `page_welcome_translations`
Testo di benvenuto per lingua dei tre form pubblici sopra.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `page_key` | `String(50)` | `volunteer` / `dealer` / `panel` |
| `lang` | `String(5)` | |
| `content` | `Text` | |
| `updated_at` | `DateTime` | |
*(unique su `page_key` + `lang`)*

### `page_faqs`
FAQ associate a una delle pagine pubbliche.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `page_key` | `String(50)` index | `dealer` / `panel` / `volunteer` |
| `question` | `Text` | |
| `answer` | `Text` | |
| `position` | `Integer` | |
| `is_active` | `Boolean` | |
| `created_at` | `DateTime` | |

### `page_faq_translations`
| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `faq_id` | FK → `page_faqs.id` (`ondelete='CASCADE'`) | |
| `lang` | `String(5)` | |
| `question` | `Text` | |
| `answer` | `Text` | |
*(unique su `faq_id` + `lang`)*

---

## Tabelle programma evento (schedule)

### `event_schedule_entries`
Voce del programma/schedule di un evento (es. un panel, un'attività, un orario di apertura).

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `event_id` | FK → `events.id` | |
| `start_time`, `end_time` | `DateTime` (`end_time` nullable) | |
| `stage` | `String(100)` nullable | |
| `color` | `String(20)` | Colore di visualizzazione |
| `display_order` | `Integer` | |

### `event_schedule_entry_translations`
| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `entry_id` | FK → `event_schedule_entries.id` (`ondelete='CASCADE'`) | |
| `lang` | `String(5)` | |
| `title` | `String(200)` | |
| `description` | `Text` nullable | |
*(unique su `entry_id` + `lang`)*

### `event_schedule_legend_items`
Voce di legenda colori del programma.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `event_id` | FK → `events.id` | |
| `color` | `String(20)` | |
| `label` | `String(100)` | |
| `display_order` | `Integer` | |

### `event_schedule_legend_item_translations`
| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `item_id` | FK → `event_schedule_legend_items.id` (`ondelete='CASCADE'`) | |
| `lang` | `String(5)` | |
| `label` | `String(100)` | |
*(unique su `item_id` + `lang`)*

### `event_schedule_stages`
Palco/sala del programma evento.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `event_id` | FK → `events.id` | |
| `name` | `String(100)` | |
| `display_order` | `Integer` | |

### `event_schedule_stage_translations`
| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `stage_id` | FK → `event_schedule_stages.id` (`ondelete='CASCADE'`) | |
| `lang` | `String(5)` | |
| `name` | `String(100)` | |
*(unique su `stage_id` + `lang`)*

---

## Tabelle notifiche e bot Telegram

### `notifications`
Notifiche in-app generiche e riusabili. `type` è una stringa libera (es. `room_transfer_executed`) usata solo per riferimento/filtro, non un enum vincolante. `dismissed_at IS NULL` = notifica attiva; nessuna distinzione letta/non letta.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `user_id` | FK → `users.id` | |
| `type` | `String(50)` | |
| `title` | `String(255)` | |
| `message` | `Text` | |
| `url` | `String(255)` nullable | |
| `related_order_id` | FK → `orders.id` nullable | Collega la notifica a un ordine, per dismettere automaticamente notifiche precedenti superate dallo stesso ordine (es. "in attesa di pagamento" quando arriva "pagato"). Nullable, popolato solo per i `notif_type` `order_created`/`order_paid`/`order_cancelled` |
| `related_request_type` | `String(30)` nullable | Collegamento polimorfico (non una vera FK, la tabella varia in base al tipo) a qualunque richiesta soggetta a decisione staff, usato per far sparire le notifiche "in attesa" superate da un esito |
| `related_request_id` | `Integer` nullable | |
| `created_at` | `DateTime` | |
| `dismissed_at` | `DateTime` nullable | |
*(indici su `user_id`+`dismissed_at` e su `related_request_type`+`related_request_id`)*

### `bot_menu_nodes`
Albero di navigazione del bot Telegram (directory/azioni/separatori), auto-referenziale.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `parent_id` | FK → `bot_menu_nodes.id` nullable | |
| `node_type` | `String(20)` | `directory` / `action` / `separator` |
| `name_it`, `name_en` | `String(50)` | |
| `description_it`, `description_en` | `String(255)` | |
| `icon` | `String(10)` | |
| `sort_order` | `Integer` | |
| `permission` | `String(100)` nullable | Permesso ACL richiesto per vedere il nodo |
| `hide_if_has_permission` | `String(100)` nullable | Nasconde il nodo se l'utente ha questo permesso |
| `action_group`, `action_key` | `String(50)` nullable | Riferimento all'azione concreta eseguita dal bot |
| `custom_text_it`, `custom_text_en` | `Text` nullable | |
| `visibility_condition` | `String(30)` nullable | Condizione di visibilità sullo stato utente, indipendente da `permission`: `room_owner` / `has_room` / `valid_ticket` / `valid_membership` |
*(unique su `parent_id`+`name_it` e su `parent_id`+`name_en`)*

---

## Tabelle RUNTS (rendicontazione fiscale)

Modulo di rendicontazione per cassa secondo il Modello D ministeriale RUNTS (sezioni A-E, lato entrata/uscita). Le entrate sono derivate dagli `OrderItem` esistenti tramite classificazione (di catalogo → mapping generale → override puntuale); le uscite sono inserite manualmente perché il sistema oggi non le traccia altrimenti.

### `runts_model_d_lines`
Una riga per ogni voce ufficiale del Modello D (sezioni A-E, lato entrata/uscita). Precaricata una tantum via seed, non modificabile dall'utente: sono le voci fisse del modello, non una tassonomia interna.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `section` | `String(1)` | `A`..`E` |
| `side` | `String(10)` | `entrata` / `uscita` |
| `number` | `Integer` | Ordine all'interno di sezione+lato |
| `label` | `String(255)` | |
*(unique su `section`+`side`+`number`)*

### `runts_category_mappings`
Regola generale: per ciascun `OrderItem.item_type`, quale voce Modello D (o NULL se escluso dal rendiconto, es. `room` - partita di giro). Solo lato entrata: le uscite non hanno una mappatura generale, la categoria si sceglie per riga direttamente su `runts_expenses`.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `item_type` | `String(20)` unique | |
| `line_id` | FK → `runts_model_d_lines.id` nullable | |
| `updated_at` | `DateTime` | |

### `runts_income_overrides`
Eccezione puntuale per una singola voce d'ordine: ha sempre precedenza sia sulla classificazione di catalogo (`Gadget`/`EventOption`) sia sulla regola generale di `runts_category_mappings` per quella voce specifica.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `order_item_id` | FK → `order_items.id` unique | |
| `line_id` | FK → `runts_model_d_lines.id` nullable | |
| `note` | `Text` nullable | |
| `created_by_user_id` | FK → `users.id` | |
| `created_at` | `DateTime` | |

### `runts_expenses`
Uscita inserita manualmente (il sistema traccia solo le entrate via `Order`).

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `fiscal_year_id` | FK → `runts_fiscal_years.id` | |
| `date` | `Date` | |
| `amount` | `Float` | |
| `line_id` | FK → `runts_model_d_lines.id` | |
| `description` | `String(255)` | Causale |
| `event_id` | FK → `events.id` nullable | |
| `attachment_path` | `String(255)` nullable | |
| `created_by_user_id` | FK → `users.id` | |
| `created_at` | `DateTime` | |

### `runts_fiscal_years`
Un anno di rendicontazione. Quando `status='closed'`, i totali entrate/uscite restano congelati (snapshot): non si ricalcolano più anche se in seguito cambia `runts_category_mappings` o vengono corretti ordini.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `start_date`, `end_date` | `Date` | |
| `status` | `String(20)` | `open` / `closed` |
| `opening_balance` | `Float` nullable | Manuale, solo per il primo anno usato dal sistema |
| `closing_balance` | `Float` nullable | Calcolato e congelato alla chiusura |
| `frozen_income_snapshot` | `Text` nullable | JSON `{categoria: {'total': float, 'order_item_ids': [...]}}`, popolato solo alla chiusura - congela la ripartizione entrate/categoria contro future modifiche di `runts_category_mappings` |
| `closed_at` | `DateTime` nullable | |
| `closed_by_user_id` | FK → `users.id` nullable | |

### `runts_fiscal_year_supplements`
Dati supplementari di un anno fiscale che il sistema non traccia tramite `Order`/`runts_expenses` (saldi patrimoniali, imposte, investimenti, costi/proventi figurativi) - inseriti a mano dal tesoriere, usati solo per compilare l'export Modello D. Tutti i campi nullable: una cella non compilata resta vuota nell'export, mai zero.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `fiscal_year_id` | FK → `runts_fiscal_years.id` unique | |
| `cash_balance`, `bank_balance` | `Float` nullable | |
| `taxes_operating`, `taxes_investment` | `Float` nullable | |
| `figurative_cost_ig`, `figurative_cost_diverse` | `Float` nullable | |
| `figurative_income_ig`, `figurative_income_diverse` | `Float` nullable | |
| `investment_ig`, `investment_diverse`, `investment_financial`, `investment_loan_repayment` | `Float` nullable | |
| `divestment_ig`, `divestment_diverse`, `divestment_financial` | `Float` nullable | |
| `financing_received` | `Float` nullable | |

---

## Altre tabelle

### `documents`
Regolamenti e documenti pubblici scaricabili.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `title` | `String(255)` | |
| `filename` | `String(255)` | File in `static/uploads/documents/` |
| `language` | `String(5)` | `it`, `en` |
| `redaction_date` | `Date` | Data di redazione del documento |
| `display_order` | `Integer` | |

### `custom_pages`
Pagine CMS gestite dall'admin (es. FAQ, info evento, ecc.).

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `slug` | `String(128)` unique | Usato come segmento URL |
| `is_active` | `Boolean` | |
| `display_order` | `Integer` | Ordine nel menu di navigazione |

### `custom_pages_translations`
*(unique su `page_id` + `lang`)*

| Colonna | Tipo |
|---------|------|
| `page_id` | FK → `custom_pages.id` |
| `lang` | `String(5)` |
| `title` | `String(255)` |
| `content` | `Text` |

### `page_seo_meta`
Override editoriale (title/description/social/keywords) per pagina e lingua. Vedi **`README-SEO.md`** per l'elenco completo delle `page_key` supportate e il motore di risoluzione (`resolve_meta`).

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `page_key` | `String(64)` | Identificativo di pagina - vedi convenzione in `README-SEO.md` |
| `lang` | `String(5)` | `it`, `en` |
| `title_template` | `String(255)`, nullable | Meta title (con placeholder variabili) - vuoto = automatico |
| `description_template` | `String(500)`, nullable | Meta description (con placeholder variabili) |
| `social_title_template` | `String(255)`, nullable | Titolo Open Graph / Twitter Card - condiviso tra le due piattaforme |
| `social_description_template` | `String(500)`, nullable | Descrizione Open Graph / Twitter Card |
| `keywords_template` | `String(255)`, nullable | Meta keywords (valore libero, separato da virgola) |
| `updated_at` | `DateTime` | |

*(unique su `page_key` + `lang`)*

### Tabelle homepage/CMS avanzato

Gestite da `app/models/cms.py` e dal blueprint admin `hero_carousel.py`/`home_content.py`, editor visuale della homepage pubblica.

| Tabella | Note |
|---------|------|
| `hero_carousels` | Un carosello (slug univoco), con intervallo/aspect-ratio/effetto transizione |
| `hero_slides` | Slide di un carosello: immagine, focal point (`focal_x`/`focal_y`), link, ordine |
| `hero_slide_translations` | Titolo/testo/etichetta link/alt-text per lingua di una slide |
| `home_content_blocks` | Blocco di contenuto homepage (`block_type`: `full`/`half`/`third`/`quarter`), stile bottone condiviso tra lingue |
| `home_content_block_translations` | Testo/bottone tradotto di un blocco |
| `home_content_rows` | Riga che raggruppa più `home_content_blocks` nel layout della homepage |
| `home_content_columns` | Colonna di una riga, associata a un blocco |
| `home_content_column_translations` | Traduzione a livello di colonna (dove non condivisa col blocco) |
| `home_sections` | Sezione della homepage (ordine di visualizzazione, attiva/disattiva) |

### `page_seo_settings`
Impostazioni SEO a livello di PAGINA, non di lingua - `noindex` e `canonical_override` non sono concetti divisibili per lingua sulla stessa pagina.

| Colonna | Tipo | Note |
|---------|------|------|
| `id` | PK | |
| `page_key` | `String(64)` unique | Stessa convenzione di `page_seo_meta.page_key` |
| `noindex` | `Boolean` default `False` | Se `True`: `<meta name="robots" content="noindex">` e la pagina viene esclusa da `sitemap_pages.xml`/`sitemap_events.xml` |
| `canonical_override` | `String(500)`, nullable | URL canonico manuale - se impostato, disattiva l'hreflang automatico su quella pagina ed esclude la pagina dalla sitemap |
| `updated_at` | `DateTime` | |

---

## Note architetturali

**Traduzioni:** ogni oggetto rivolto agli utenti - eventi, biglietti, gadget, opzioni, camere, pagine, ruoli di partecipazione, staff evento, programma evento, FAQ - ha una tabella `entità_translations` (o `entità_translation`, dipende dal modulo) accanto a quella principale. A runtime la lingua si sceglie dal contesto di sessione, con fallback `it` → prima disponibile.

**Versioning profili:** `user_profiles` non ha una riga per utente ma una catena storica di versioni; solo quella con `is_latest=True` è la corrente. Usare sempre `User.get_profile()`, o filtrare esplicitamente per `is_latest=True` - un `UserProfile.query.filter_by(user_id=x).first()` diretto può restituire una versione vecchia.

**Snapshot su ricevute e ordini:** `receipts.issuer_data`, `receipts.items_snapshot`, `order_items.description`, `order_rooms.room_name_snapshot`, `order_items.unit_price`, `orders.gateway_fee_amount`/`gateway_fee_fixed_amount` e `event_rooms.room_type_name_snapshot` sono tutti dati congelati al momento della transazione: non vanno mai ricalcolati dalle tabelle correnti, altrimenti si riscrive la storia fiscale.

**Self-join ordini:** `orders.linked_order_id` collega l'ordine di quota associativa (figlio) all'ordine evento (padre) quando i due sono acquistati insieme nello stesso checkout, flusso `MEMBERSHIP_PAYMENT_FLOW=sequential`. `orders.cascade_parent_id` è un altro self-join ma con un significato diverso: registra un'auto-cancellazione a cascata cross-albero (es. una camera indipendente cancellata insieme a un biglietto), anche quando i due ordini non hanno mai condiviso un `order_path`. Cron e flussi admin gestiscono entrambi la cancellazione padre → cascata figli.

**Doppio catalogo gadget:** un sistema legacy per-evento (`event_gadgets`/`event_gadget_variants`/`event_gadgets_translations`) convive con un catalogo globale slegato dagli eventi (`gadgets`/`gadget_variants`/`gadget_translations`, collegato a eventi/biglietti tramite `event_shop_gadgets`/`ticket_included_gadgets`). Le funzionalità più recenti - RUNTS, distribuzione al check-in via `order_gadget_distributions` - sono costruite solo sul catalogo globale.

**Pattern rimborsi/credito residuo:** `credit_ledger_entries` resta l'unico ledger append-only da cui si ricava quanto credito ha davvero un utente (somma di `amount`) - niente righe modificate o cancellate, solo storni di segno opposto quando serve annullare qualcosa. `refund_locks` è invece uno stato a parte, transitorio: blocca temporaneamente il credito di un utente mentre lo staff prepara o esegue un rimborso reale, così lo stesso credito non finisce consumato due volte durante l'operazione. `refund_records`, il vecchio modello rimosso il 2026-08-09, non esiste più: il report rimborsi legge solo `CreditLedgerEntry(entry_type='cash_refund')`, senza unire nulla a uno storico esterno. Dal 2026-08-09 (spec "fee differita") ogni entry di origine (`order_cancelled`/`room_reduction`) porta anche `gross_remaining` e `fee_pct_pending`: `_draw_from_wallet` (`app/services/credit_service.py`) attinge da queste origini - partendo dalle più economiche per `fee_pct_pending` - per calcolare quanta fee di incasso (IN) va davvero sottratta a ogni consumo o rimborso, non più una semplice stima in nota. Quando un ordine figlio è pagato nello stesso movimento gateway del padre (`gateway_fee_fixed_amount=0.0` di proposito), `_draw_from_wallet` risale al padre via `linked_order_id` per recuperare la vera quota fissa, e marca `gateway_fee_fixed_charged_at` **sul padre** in modo che non venga reclamata due volte da un fratello rimborsato più avanti. Flusso completo lato staff in `README-RIMBORSI.md`.

**Fee gateway IN/OUT asimmetriche per gateway, non simmetriche per default:** le 18 `AppSetting` `FEE_{STRIPE,PAYPAL,WIRE}_{IN,OUT}_{PERCENT,FIXED,ENABLED}` non costano uguale sui tre gateway, ed è una realtà di business che il codice da solo non rivela. Stripe e PayPal trattengono la propria commissione sui soldi che l'associazione riceve (costo IN reale, sempre presente), ma **non hanno un costo OUT reale per l'associazione** quando si invia un rimborso - è il destinatario ad assorbirlo - quindi `FEE_STRIPE_OUT_ENABLED`/`FEE_PAYPAL_OUT_ENABLED` vanno tenuti `False` nella normalità. Il bonifico funziona al contrario: nessun costo per ricevere (`FEE_WIRE_IN_*` a 0), ma un costo bancario vero per inviarne uno (`FEE_WIRE_OUT_ENABLED=True`, con percentuale e fisso configurati). Se uno di questi flag diverge dagli altri o dal default del seed (`init-setup.py`, che li porta tutti a `'true'` solo per uniformità di codice), non è detto sia un errore da correggere: verificare prima se è una scelta di business voluta.

**Pattern gestione camere avanzata (`EventRoom`):** con `booking_mode='internal'` e il modulo avanzato attivo, `event_rooms` prende il posto di `order_rooms` come entità "viva" della camera: sopravvive al singolo ordine che l'ha generata e regge occupanti multipli (`event_room_occupants`), inviti/richieste (`room_invitations`), cambio proprietà (`room_ownership_transfers`) e modifiche post-vendita con conguaglio economico (`room_date_change_requests`, `room_type_change_requests` - entrambe possono generare credito residuo su una riduzione). `order_rooms` non cambia e resta in uso per i booking mode `external_email`/`external_link`.

**Pattern RUNTS come snapshot fiscale annuale:** `runts_fiscal_years` fa da contenitore per l'anno di rendicontazione. Finché resta `open`, i totali si calcolano a runtime dagli `order_items` classificati (via `runts_category_mappings`, con le eccezioni di `runts_income_overrides`) più le `runts_expenses` inserite a mano. Alla chiusura (`status='closed'`) i totali si congelano in `frozen_income_snapshot` e da lì non seguono più eventuali correzioni successive a classificazione o ordini - lo stesso principio già visto per le ricevute fiscali.

**Riferimenti polimorfici (non-FK):** diverse tabelle usano una coppia `*_type`/`*_id` al posto di una FK diretta, per puntare a entità di tipo variabile: `credit_ledger_entries.related_request_type`/`related_request_id`, `notifications.related_request_type`/`related_request_id`, `system_logs.target_type`/`target_id` (e, storicamente, `refund_records.source_type`/`source_id`, prima che la tabella sparisse il 2026-08-09 - vedi sopra). Su questi campi non c'è alcun vincolo referenziale a livello DB: l'integrità è garantita solo lato applicazione.
