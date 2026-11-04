# Gadgets: catalog, warehouse stock and photo gallery

Global gadget catalog (`gadgets`), warehouse stock and photo gallery. Schema in [`README-DATABASE_EN.md`](README-DATABASE_EN.md), order occupancy rule in [`README-AVAILABILITY_EN.md`](README-AVAILABILITY_EN.md).

## Catalog and types

- `Gadget.gadget_type`: `ticket_only` (ticket bundle only), `shop_only` (event shop only), `both`.
- `shop_visibility` (`all_events` / `specific_events`) and `ticket_availability` (`all_tickets` / `specific_tickets`) restrict visibility through `event_shop_gadgets` and `ticket_included_gadgets`.
- Admin management: `/admin/gadgets` (`app/blueprints/admin/gadgets.py`, saved by `gadget_save`).
- The old per-event gadget system (`EventGadget`, tables `event_gadgets`, `event_gadget_variants`, `event_gadgets_translations`) was retired (v1.132.0, migration `b3d8f1a6c5e2`): only the global catalog exists. The "Gadget as a gift" coupon (`Coupon.target_gadget_id`) and the gadget names in the income statistics use the catalog.
- The `event_shop_gadgets` link no longer has a per-event cap (`quantity_available` removed): the only quantity limit is the gadget/variant stock.

## Variants

- `GadgetVariant` (size, color, etc.): name, optional price (`price_override`), photo, order, active/inactive.
- Order: in the catalog modal the rows are dragged by the handle; the JS renumbers `variant_order[]` (1..n) and the order is saved with the gadget (v1.98.0).
- Name in the alternative languages (`LANGUAGES` after the first): `variant_name_<lang>[]` fields, table `gadget_variant_translations`. In the modal the language tabs at the top (sticky while scrolling) are the only ones and switch name, description, variant label and variant names together (v1.98.1). Empty = main name. Event page, checkout summary and cart use `GadgetVariant.localized_name`; admin, POS and statistics keep the main name (v1.98.0).
- A gadget with at least one active variant has stock per variant only: the gadget-level `stock_quantity` is cleared on save and ignored by `get_gadget_availability`.
- Optional variant color (`GadgetVariant.color`, lowercase `#rrggbb`; other values → no color): "Colore" column in the modal, color picker + "Nessun colore" (hidden `variant_color[]` field aligned by index; if the field is missing from the POST the color is left unchanged). Used as the slice color in the per-gadget charts of `/admin/stats` (v1.107.0).

## Warehouse stock

Columns on `Gadget` and `GadgetVariant`: `stock_quantity` (nullable) and `stock_paid_baseline` (not null, default 0). Logic in `app/services/inventory_service.py` (`get_gadget_stock`, `apply_stock_count`, `parse_stock_input`, `stock_display_value`).

| `stock_quantity` value | Meaning |
|---|---|
| `NULL` (empty field) | Stock not managed: unlimited availability |
| `0` | Sold out |
| `N > 0` | Last physical count entered by staff |

### Formula

For a subject (the variant if present, otherwise the gadget), over non-void `OrderItem` rows (`is_void` false):

- `paid_now` = sum of quantities of `paid` orders.
- Physical stock = `stock_quantity - (paid_now - stock_paid_baseline)`.
- Available = physical stock - sum of rows of orders that hold inventory but are not paid. Since v1.71.0 an order holds inventory if it is `paid`, or `pending_payment`/`pending_membership` with `hold_until` in the future: unpaid orders without a hold do not reduce availability.

Properties:

- No payment timestamp is needed: an order created before a restock and paid after it still decrements stock, because it raises `paid_now`.
- Cancelling a paid order lowers `paid_now`: the piece returns to stock (cancellation = return).
- All rows with gadgets are included: event shop, POS, gadgets bundled in tickets (price 0).

### Gadgets included in the ticket: never blocking

Bundle rows (`is_ticket_bundle=True`) count against stock but never block sale or payment: checkout (`process_payment`), "Pay now"/PayPal pre-capture/approval/promotion (`order_hold_service.find_unavailable_items`), cron sold-out warnings and the POS ignore them in availability checks. Stock may go negative; staff see it as oversold. A shop (non-bundle) row of the same gadget at stock 0 is still blocked.

### Gadgets included in the ticket: order

In the event editor (Tickets) included gadgets are reordered by dragging each gadget's handle (`bi-grip-vertical`); the `admin.ticket_gadget_reorder` route (POST JSON `{order: [link ids]}`, `event.manage`) rewrites `TicketIncludedGadget.display_order` from 1. The order applies to the event page, ticket summary, transfer email, POS and cart rows (ties broken on `id`). The "Add gadget" dropdowns in Tickets and Shop are sorted alphabetically by Italian name.

### Gadgets common to all tickets

A gadget is common when it is included in every ticket of the event (at least two tickets; with only one, its gadgets stay specific). No dedicated table: it is an intersection computed on `TicketIncludedGadget` (`_common_gadget_ids` in `admin/events.py`), so cart, POS, emails, stock and transfers are unchanged.

- "Gadgets common to all tickets" row at the top of the Tickets tab: add (`ticket_common_gadget_add`, if the gadget is already on some tickets its quantity is made uniform), quantity (`ticket_common_gadget_quantity`), removal (`ticket_common_gadget_remove`) and reorder (`ticket_common_gadget_reorder`) act on all tickets.
- In the ticket data, common gadgets always come before the specific ones, in the same order (`_normalize_ticket_gadget_order`). In the editor each ticket row shows only the specific ones, with the note "Common gadgets excluded." (v1.99.1). Removing a common gadget from a single ticket is refused.
- A new ticket receives the common gadgets of the existing tickets (with the first ticket's quantity), then the `add_to_all_tickets` gadgets.
- Already paid orders do not change: bundle rows are created at purchase time (v1.99.0).

### Gadgets on sale in the event shop: order

In the event editor Shop tab, the "Gadgets on sale" rows are reordered by dragging the handle on the left; the `admin.event_shop_gadget_reorder` route (POST JSON `{order: [link ids]}`, `event.manage`) rewrites `EventShopGadget.display_order` from 1. The order applies to the event page, POS and statistics (ties broken on `id`).

### Public shop: sold-out items hidden

On the event page shop gadgets, variants and options with available `<= 0` are not shown (bulk computation: `get_gadget_stock_bulk`, `get_options_remaining_bulk`). A gadget with variants is hidden when all its active variants are sold out; otherwise only the sold-out variants are removed from the selector. Exceptions: mandatory options (`is_forced`), gadgets included in the ticket, unmanaged stock (always shown) and items the user already bought or has pending payment (kept visible for reductions; a sold-out gadget shows "Sold out" with no add-to-cart). POS and admin do not filter. The event shop tab (admin) shows per-variant stock.

### Restock and admin form

- The entered value is always the new physical count; saving it sets `stock_quantity = value` and `stock_paid_baseline = paid_now`.
- The field is prefilled with `max(physical stock, 0)`. The shown value is submitted in a hidden field: the new count is applied only if the submitted value differs from the shown one. Saving the form without touching the number leaves stock unchanged and concurrent sales made in the meantime are not undone.
- If physical stock is negative (oversold) the form shows an oversold hint.
- Invalid value (gadget or variant stock): dedicated flash message and the **whole save is aborted** (no gadget field is changed).
- Per-variant stock uses the same logic; the gadget list has a stock column.

### Event statistics

In event statistics gadget rows have no total; stock appears in the note (`stock: N physical, M available`, `event_stats_service`).

### Operational rule: delivered gadgets are not cancellable

A gadget already delivered must not be cancelled; it is cancelled and refunded only if returned. The rule is **not enforced by the system**: `OrderGadgetDistribution` exists as a table but no flow populates it, so this is an operational rule for staff.

## Photo gallery

- Table `gadget_images` (`GadgetImage`): up to 12 photos per gadget (`GALLERY_MAX_IMAGES`).
- The first photo (by `display_order`) is the cover and is synced to `Gadget.image`.
- Admin: add by click, drag-and-drop or Ctrl+V (paste); reorder by drag (Sortable). The `gallery_order` field stays disabled until the JS submit enables it: if JS fails the gallery is left untouched.
- Client-side downscale (`js/admin/gadget-gallery.js`): before submit, new gallery photos and variant images are downscaled in the browser to Full HD (1920 px on the long side), JPEG/WebP quality 0.85 (PNG stays PNG under 1.5 MB, otherwise WebP with transparency); smaller images are left as they are (no upscaling). The total file size is checked against the server limit (`MAX_CONTENT_LENGTH`, passed by the template as `data-max-upload-bytes`, 90% threshold): above it the submit is blocked with a message and `gallery_order` stays disabled. The server still downscales to 1920 px (`GADGET_IMAGE_MAX_PX`).
- Per-variant photo (`GadgetVariant.image`): in the lightbox the selected variant's photo is shown first.
- Lightbox with all the gadget's photos (arrows, swipe, keyboard) on the event page (shop and gadgets included in the ticket) and in "Ticket extras" (`manage_addons`).
- `Gadget.images` is `lazy='select'`: pages that show the gallery (event page, `manage_addons`) preload it in bulk with `preload_gadget_images` (one query); POS, cron and receipts do not load photos.
- `data-gallery` (lightbox) uses the WebP sibling when it exists (`picture_src`). The selected variant's image is inserted before the badges, so the `1/N` counter stays visible.
- The modal API (`gadget_api_detail`) returns only active variants: inactive ones are not reactivated by saving.

## Files and storage

- Path: `static/uploads/gadgets/<gadget_id>/`; images are converted to WebP on save.
- File name: unique prefix + sanitized original name, truncated (extension kept) so the relative path fits the 128-character column.
- Variant images are validated together with the gallery before any file is written. On failure the newly uploaded files (gallery and variants) are removed; photos removed from the gallery and replaced or deleted variant images are removed from disk only after the commit.

## Paste/drag upload

The `WoImageUpload` component accepts the `accept` option and the declarative `data-wo-dnd` wiring. It is applied to RUNTS expenses, GDPR, volunteer attachments and rules PDFs. Permanent rule: every upload supports paste and drag-and-drop; the markup test `test/test_upload_dnd_markup.py` enforces it.

## Migrations

- `d8e2b6f4a1c9`: adds `stock_quantity`/`stock_paid_baseline` to `gadgets` and `gadget_variants`; removes `event_shop_gadgets.quantity_available` and `gadget_variants.quantity`.
- `e3a7c5d9b2f1`: creates `gadget_images` and migrates `gadgets.image` into it as the first photo.
- `c4e8a1d6f293`: adds `gadget_variants.color` (VARCHAR(7), optional).

Applied by `python upgrade-db.py`.
