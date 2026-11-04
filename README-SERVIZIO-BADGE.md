# Servizio badge

Pagina staff `/admin/badge-service` per comporre e scaricare un badge su richiesta (ristampa di un badge perso o badge aggiuntivo) per un utente del portale. Non scrive nulla nel DB: nessun `EventBadge`, ordine o modifica di profilo.

## Chi può usarlo

- Permesso `badge.service` ("Eventi - Servizio badge"), definito in `init-setup.py:PERMISSIONS`.
- Ruoli: Direttivo, Segreteria, Cassa, Check-in; Admin tramite `admin.all`.
- Voce "Servizio badge" nel menu Eventi. Ogni route ha `@permission_required('badge.service')`.
- Al deploy rieseguire `init-setup.py` (il seeder aggiunge i permessi mancanti anche ai ruoli esistenti).

## Flusso della pagina

1. Ricerca utente (username, email, numero tessera, nome, cognome; minimo 2 caratteri, massimo 10 risultati). Gli utenti anonimizzati GDPR (`deleted_user_*`) non compaiono.
2. Scelta dell'evento (predefinito: primo evento non concluso, altrimenti l'ultimo): decide DPI di export, icona fursuit, nome evento e livelli.
3. Dati precompilati dal profilo/profilo pubblico: campi `field_1..field_4`, foto, tipo (personale/fursuit), icona fursuit, livello. Tutti modificabili tranne numero tessera e QR.
4. Opzionale: "Ricarica" di un badge già esistente dell'utente (stesso modello, testi, foto, tipo, livello). L'originale non viene modificato.
5. Modello: tutti i `BadgeTemplate` attivi con layout.
6. Anteprima JPEG aggiornata a ogni modifica (`POST /admin/badge-service/preview`, `Cache-Control: no-store`).
7. Contenuto dello ZIP (v1.138.0): select Contenuto (Dati + badge, Solo dati (CSV + file), Solo badge) e casella Elementi separati sopra Salva, le stesse della barra Esporta di Badge › Stampa (macro `admin/_badge_export_content.html`). Predefinito: Dati + badge con Elementi separati spuntata, cioè lo ZIP delle versioni precedenti. Con Solo dati la casella è disattivata. Cambiare queste scelte non rigenera l'anteprima.
8. Salva (`POST /admin/badge-service/export`): scarica lo ZIP via fetch. Il pulsante resta disattivato con una rotella finché la risposta non arriva, per evitare doppi export; un errore compare sotto il pulsante (JSON 400 per le richieste XHR). Cancella (`POST /admin/badge-service/clear`): svuota la cartella temporanea dell'operatore.

Altre route: `GET /users?q=`, `GET /user/<id>?event_id=`, `POST /photo`.

Sorgenti della foto (campo `photo`): `badge:<id>` (badge dell'utente, con ripiego sulla foto del profilo pubblico se il file manca), `profile` (solo se il profilo è nell'elenco pubblico), `temp:<nome>` (file temporaneo caricato dall'operatore), vuoto per nessuna foto.

## Contenuto dello ZIP

Nome: `ServizioBadge_<evento>_<badge>_<AAAAMMGG-HHMM>.zip`. Lo genera `write_single_badge_zip` (`badge_export_service.py`), lo stesso del singolo badge di Badge › Stampa, con il modello scelto nel modulo: stessi formati, DPI e nomi.

- `badge_<nome>.png`: badge composto (Dati + badge, Solo badge).
- `elementi/<nome>/element_*`: immagini dei singoli elementi, con Elementi separati spuntata. Fino alla v1.137 erano `elementi/<nome>_element_*`.
- `data/`: `Badge_<nome>.csv`, QR, sfondo statico `background_<id modello>.png`, foto (Dati + badge, Solo dati).
- Se il modello non ha layout e il contenuto comprende i badge: `nessun_layout.txt` al posto del badge composto.

Una richiesta senza il campo `content` (pagina rimasta aperta da prima del deploy, chiamate dirette) riceve lo ZIP predefinito.

Lo ZIP è generato nella richiesta e restituito al browser: nessuna copia resta sul server.

## File temporanei e pulizia

- Cartella per operatore: `storage_path('private_storage', 'badge_service_tmp', <id operatore>)`, mai sotto `static/`.
- Upload (clic, trascinamento, Ctrl+V): solo immagini raster, SVG non accettati (PIL li rifiuta); ricodificate in JPEG (miniatura 600x800, qualità 85), nome generato (32 cifre esadecimali + `.jpg`).
- Un operatore non vede né cancella i file di un altro.
- Pulsante Cancella: svuota la propria cartella.
- Super cron, Task 12: `cleanup_stale_temp()` elimina i file più vecchi di 24 ore (`TEMP_MAX_AGE_SECONDS = 86400`) e le cartelle vuote; errori in `minor_errors`.

## Registro attività

- `badge.service.export`: operatore, utente, modello, evento, tipo, foto, `source_badge_id` se ricaricato, contenuto (`content`) ed elementi separati (`separate_elements`). Nessuna riga per gli export falliti.
- `badge.service.clear`: svuotamento della cartella.
- Anteprima e upload foto sono esclusi dal registro (`_AUDIT_SKIP`).

## Limiti

- Utente senza profilo (`UserProfile` con `is_latest=True`), dalla v1.139.0: badge vuoto, cioè campi vuoti, nessuna foto, nessun numero tessera e nessun QR. Anteprima ed export funzionano. Prima della v1.139.0 l'utente era rifiutato. Il servizio non crea profili bozza: render ed export leggono il profilo con `badge_svg_service._latest_profile`, che non usa `User.get_profile()`.
- Numero tessera e QR dipendono solo da `id_member`, assegnato all'ammissione del socio (v1.125.0): un socio approvato senza quota pagata li ha comunque.
- Gli utenti anonimizzati GDPR sono esclusi da ricerca e dati.
- Senza numero tessera (`id_member`) il badge non ha QR; il badge fursuit non ha mai QR.
- Se il render dello ZIP fallisce compare un messaggio flash e si torna alla pagina.

## File coinvolti

- `connet-suite/app/blueprints/admin/badge_service.py`
- `connet-suite/app/services/badge_service_desk.py`
- `connet-suite/app/templates/admin/badge_service.html`
- `connet-suite/app/static/js/admin-badge-service.js`
- `connet-suite/app/services/badge_export_service.py` (`write_single_badge_zip`, `parse_export_options`), `badge_svg_service.py` (agganci `_photo_override_path`, `_fursuit_icon_override`)
- `connet-suite/app/templates/admin/_badge_export_content.html` (select Contenuto e casella Elementi separati)
- `connet-suite/app/cron.py` (Task 12), `connet-suite/init-setup.py`

## Test

- `test/test_badge_service_render_hooks.py`
- `test/test_badge_service_desk.py`
- `test/test_badge_service_routes.py`
- `test/test_badge_export_single.py` (contenuto dello ZIP)

```bash
docker exec connet_web pytest -q test/test_badge_service_render_hooks.py test/test_badge_service_desk.py test/test_badge_service_routes.py
```
