# Gadget: catalogo, giacenza di magazzino e galleria foto

Catalogo gadget globale (`gadgets`), giacenza di magazzino e galleria foto. Schema in [`README-DATABASE.md`](README-DATABASE.md), regola di occupazione degli ordini in [`README-DISPONIBILITA.md`](README-DISPONIBILITA.md).

## Catalogo e tipi

- `Gadget.gadget_type`: `ticket_only` (solo bundle biglietto), `shop_only` (solo shop evento), `both`.
- `shop_visibility` (`all_events` / `specific_events`) e `ticket_availability` (`all_tickets` / `specific_tickets`) restringono la visibilità tramite `event_shop_gadgets` e `ticket_included_gadgets`.
- Gestione in admin: `/admin/gadgets` (`app/blueprints/admin/gadgets.py`, salvataggio in `gadget_save`).
- Il vecchio sistema gadget per evento (`EventGadget`, tabelle `event_gadgets`, `event_gadget_variants`, `event_gadgets_translations`) è stato dismesso (v1.132.0, migrazione `b3d8f1a6c5e2`): esiste solo il catalogo globale. Il coupon "Gadget in Regalo" (`Coupon.target_gadget_id`) e i nomi gadget delle statistiche introiti usano il catalogo.
- Il collegamento `event_shop_gadgets` non ha più un tetto per evento (`quantity_available` rimosso): l'unico limite quantitativo è la giacenza del gadget/variante.

## Varianti

- `GadgetVariant` (taglia, colore, ecc.): nome, prezzo opzionale (`price_override`), foto, ordine, attiva/non attiva.
- Ordine: nel modale del catalogo si trascinano le righe dalla maniglia; il JS rinumera `variant_order[]` (1..n) e l'ordine si salva col gadget (v1.98.0).
- Nome nelle lingue alternative (`LANGUAGES` dopo la prima): campi `variant_name_<lang>[]`, tabella `gadget_variant_translations`. Nel modale le linguette lingua in cima (fisse scorrendo) sono le uniche e cambiano insieme nome, descrizione, etichetta variante e nomi delle varianti (v1.98.1). Vuoto = nome principale. Pagina evento, riepilogo checkout e carrello usano `GadgetVariant.localized_name`; admin, cassa POS e statistiche restano sul nome principale (v1.98.0).
- Un gadget con almeno una variante attiva ha giacenza solo per variante: `stock_quantity` del gadget viene azzerato al salvataggio e ignorato da `get_gadget_availability`.
- Colore facoltativo della variante (`GadgetVariant.color`, `#rrggbb` minuscolo; altri valori → nessun colore): colonna "Colore" nel modale, selettore colore + "Nessun colore" (campo nascosto `variant_color[]` allineato per indice; se il campo manca nel POST il colore resta invariato). Usato come colore dello spicchio nei grafici per gadget di `/admin/stats` (v1.107.0).

## Giacenza di magazzino

Colonne su `Gadget` e `GadgetVariant`: `stock_quantity` (nullable) e `stock_paid_baseline` (not null, default 0). Logica in `app/services/inventory_service.py` (`get_gadget_stock`, `apply_stock_count`, `parse_stock_input`, `stock_display_value`).

| Valore `stock_quantity` | Significato |
|---|---|
| `NULL` (campo vuoto) | Giacenza non gestita: disponibilità illimitata |
| `0` | Esaurito |
| `N > 0` | Ultimo conteggio fisico inserito dallo staff |

### Formula

Per un soggetto (variante se presente, altrimenti gadget), sulle righe `OrderItem` non annullate (`is_void` falso):

- `paid_now` = somma delle quantità degli ordini `paid`.
- Giacenza fisica = `stock_quantity - (paid_now - stock_paid_baseline)`.
- Disponibile = giacenza fisica - somma delle righe di ordini che occupano inventario ma non sono pagati. Dalla v1.71.0 un ordine occupa se `paid` oppure `pending_payment`/`pending_membership` con `hold_until` nel futuro: gli ordini non pagati senza riserva non riducono la disponibilità.

Proprietà:

- Non serve un timestamp di pagamento: un ordine creato prima di un carico e pagato dopo scala comunque, perché aumenta `paid_now`.
- Annullare un ordine pagato riduce `paid_now`: il pezzo rientra in giacenza (annullamento = reso).
- Sono incluse tutte le righe con gadget: shop evento, POS, gadget inclusi nei biglietti (bundle a prezzo 0).

### Gadget inclusi nel biglietto: mai bloccanti

Le righe bundle (`is_ticket_bundle=True`) contano in giacenza ma non bloccano mai vendita e pagamento: checkout (`process_payment`), "Paga ora"/pre-capture PayPal/approvazione/promozione (`order_hold_service.find_unavailable_items`), avvisi cron di esaurimento e cassa POS le ignorano nei controlli di disponibilità. La giacenza può andare in negativo; lo staff lo vede come venduto oltre giacenza. Una riga shop (non bundle) dello stesso gadget a giacenza 0 resta bloccata.

### Gadget inclusi nel biglietto: ordine

Nell'editor evento (Biglietti) i gadget inclusi si riordinano trascinando la maniglia (`bi-grip-vertical`) di ciascun gadget; la route `admin.ticket_gadget_reorder` (POST JSON `{order: [id link]}`, `event.manage`) riscrive `TicketIncludedGadget.display_order` da 1. L'ordine vale per pagina evento, riepilogo biglietto, email di cessione, POS e righe del carrello (spareggio su `id`). Le tendine "Aggiungi gadget" di Biglietti e Shop sono in ordine alfabetico per nome italiano.

### Gadget comuni a tutti i biglietti

Un gadget è comune se è incluso in tutti i biglietti dell'evento (almeno due biglietti; con uno solo i suoi gadget restano specifici). Nessuna tabella dedicata: è un'intersezione calcolata sui `TicketIncludedGadget` (`_common_gadget_ids` in `admin/events.py`), quindi carrello, cassa, email, giacenze e cessioni non cambiano.

- Riga "Gadget comuni a tutti i biglietti" in cima alla scheda Biglietti: aggiunta (`ticket_common_gadget_add`, se il gadget c'è già su qualche biglietto ne uniforma la quantità), quantità (`ticket_common_gadget_quantity`), rimozione (`ticket_common_gadget_remove`) e riordino (`ticket_common_gadget_reorder`) agiscono su tutti i biglietti.
- Nei biglietti (dati) i comuni stanno sempre prima degli specifici, nello stesso ordine (`_normalize_ticket_gadget_order`). Nell'editor la riga di ciascun biglietto mostra solo gli specifici, con la nota "Esclusi i gadget in comune." (v1.99.1). La rimozione di un comune dal singolo biglietto è rifiutata.
- Un nuovo biglietto riceve i comuni dei biglietti esistenti (con la quantità del primo), poi i gadget `add_to_all_tickets`.
- Gli ordini già pagati non cambiano: le righe bundle si creano al momento dell'acquisto (v1.99.0).

### Gadget in vendita nello shop evento: ordine

Nella scheda Shop dell'editor evento le righe di "Gadget in Vendita" si riordinano trascinando la maniglia a sinistra; la route `admin.event_shop_gadget_reorder` (POST JSON `{order: [id link]}`, `event.manage`) riscrive `EventShopGadget.display_order` da 1. L'ordine vale per pagina evento, cassa POS e statistiche (spareggio su `id`).

### Shop pubblico: esauriti nascosti

Nella pagina evento i gadget dello shop, le varianti e le opzioni con disponibile `<= 0` non vengono mostrati (calcolo in blocco: `get_gadget_stock_bulk`, `get_options_remaining_bulk`). Un gadget con varianti è nascosto quando tutte le varianti attive sono esaurite; altrimenti dal selettore spariscono solo le varianti esaurite. Eccezioni: opzioni obbligatorie (`is_forced`), gadget inclusi nel biglietto, giacenza non gestita (sempre visibile) e articoli che l'utente ha già acquistato o in attesa di pagamento (restano visibili per la riduzione; il gadget esaurito mostra "Esaurito" senza aggiunta al carrello). Cassa POS e admin non filtrano. La scheda shop dell'evento (admin) mostra la giacenza per variante.

### Carico e form admin

- Il valore inserito nel campo è sempre il nuovo conteggio fisico; salvandolo si impostano `stock_quantity = valore` e `stock_paid_baseline = paid_now`.
- Il campo è precompilato con `max(giacenza fisica, 0)`. Il valore mostrato è inviato in un campo nascosto: il nuovo conteggio viene applicato solo se il valore inviato differisce da quello mostrato. Salvare il form senza toccare il numero non altera la giacenza e le vendite concorrenti avvenute nel frattempo non vengono annullate.
- Se la giacenza fisica è negativa (venduto oltre il conteggio) il form mostra un avviso di venduto oltre giacenza.
- Valore non valido (giacenza del gadget o di una variante): flash dedicato e l'**intero salvataggio viene annullato** (nessun campo del gadget viene modificato).
- Giacenza per variante con la stessa logica; elenco gadget con colonna giacenza.

### Statistiche evento

Nelle statistiche evento le righe gadget non riportano un totale; la giacenza compare nella nota (`magazzino: N fisici, M disponibili`, `event_stats_service`).

### Regola operativa: consegnato non annullabile

Un gadget già consegnato non va annullato; si annulla e rimborsa solo se restituito. La regola **non è applicata dal sistema**: `OrderGadgetDistribution` esiste come tabella ma nessun flusso la popola, quindi è una regola operativa dello staff.

## Galleria foto

- Tabella `gadget_images` (`GadgetImage`): fino a 12 foto per gadget (`GALLERY_MAX_IMAGES`).
- La prima foto (per `display_order`) è la copertina e viene sincronizzata con `Gadget.image`.
- Admin: aggiunta con click, trascinamento o Ctrl+V (incolla); riordino con drag (Sortable). Il campo `gallery_order` è disabilitato finché il submit JS non lo abilita: se il JS fallisce la galleria non viene toccata.
- Riduzione lato client (`js/admin/gadget-gallery.js`): prima dell'invio le foto nuove della galleria e le immagini delle varianti vengono ridotte nel browser a Full HD (1920 px sul lato lungo), JPEG/WebP qualità 0,85 (PNG resta PNG se sotto 1,5 MB, altrimenti WebP con trasparenza); le immagini già più piccole restano invariate (nessun ingrandimento). Il totale dei file viene confrontato con il limite del server (`MAX_CONTENT_LENGTH`, passato dal template con `data-max-upload-bytes`, soglia 90%): oltre il limite l'invio è bloccato con un messaggio e `gallery_order` resta disabilitato. Il server riduce comunque a 1920 px (`GADGET_IMAGE_MAX_PX`).
- Foto per variante (`GadgetVariant.image`): nel lightbox la foto della variante selezionata viene mostrata per prima.
- Lightbox con tutte le foto del gadget (frecce, swipe, tastiera) nella pagina evento (shop e gadget inclusi nel biglietto) e in "Extra biglietto" (`manage_addons`).
- `Gadget.images` è `lazy='select'`: le pagine che mostrano la galleria (pagina evento, `manage_addons`) la precaricano in blocco con `preload_gadget_images` (una query); cassa, cron e ricevute non caricano le foto.
- `data-gallery` (lightbox) usa la variante WebP quando esiste (`picture_src`). L'immagine della variante selezionata viene inserita prima dei badge, così il contatore `1/N` resta visibile.
- L'API del modal (`gadget_api_detail`) restituisce solo le varianti attive: le disattivate non vengono riattivate dal salvataggio.

## File e storage

- Percorso: `static/uploads/gadgets/<gadget_id>/`; le immagini sono convertite in WebP al salvataggio.
- Nome file: prefisso univoco + nome originale ripulito, accorciato (estensione mantenuta) perché il percorso relativo stia nei 128 caratteri della colonna.
- Le immagini delle varianti sono validate insieme alla galleria prima di scrivere qualunque file. In caso di errore i file appena caricati (galleria e varianti) vengono rimossi; foto tolte dalla galleria e immagini di varianti sostituite o eliminate vengono cancellate dal disco solo dopo il commit.

## Upload incolla/trascina

Il componente `WoImageUpload` accetta l'opzione `accept` e il cablaggio dichiarativo `data-wo-dnd`. È applicato a RUNTS uscite, GDPR, allegati volontari e PDF regolamenti. Regola permanente: ogni upload supporta incolla e trascinamento; il test di markup `test/test_upload_dnd_markup.py` la impone.

## Migrazioni

- `d8e2b6f4a1c9`: aggiunge `stock_quantity`/`stock_paid_baseline` a `gadgets` e `gadget_variants`; rimuove `event_shop_gadgets.quantity_available` e `gadget_variants.quantity`.
- `e3a7c5d9b2f1`: crea `gadget_images` e vi migra `gadgets.image` come prima foto.
- `c4e8a1d6f293`: aggiunge `gadget_variants.color` (VARCHAR(7), facoltativo).

Applicate da `python upgrade-db.py`.
