# Public location pages

Since v1.103.0 (spec `docs/superpowers/specs/2026-10-13-pagina-location-design.md`) every location can have a public presentation page.

Italian version: [README-LOCATION.md](README-LOCATION.md).

## Model

| Element | Notes |
| --- | --- |
| `locations.page_active` | page active (off by default, existing locations included) |
| `locations.slug` | `slugify(name)`, `-2`/`-3` for duplicates; recomputed on every save, so it follows the venue name (no redirect from old slugs) |
| `location_translations` (`LocationTranslation`) | presentation text per language (`location_id`, `lang`, `content`), HTML cleaned with `sanitize_content_with_embeds` |
| `location_page_sections` (`LocationPageSection`) | section order: `presentation` (one only) and `content_row` (`ref_id` = `HomeContentRow`) |
| `home_content_rows.location_id` | NULL = home row; set = row of that location's page (with `scope='location'`, v1.104.0) |

Deleting the location cascades to texts, sections and rows.

Logic in `app/services/location_page_service.py`:
- `assign_location_slug`, `location_content` (falls back to Italian), `set_location_content`;
- `ensure_presentation_section`, `ordered_sections`;
- `location_events`: published and visible events; running and upcoming by ascending start, then past ones from the most recent;
- `navbar_locations`: active pages in alphabetical order;
- `location_page_images`.

## Admin (`/admin/locations/edit/<id>`)

- "Tassa di Soggiorno" (tourist tax) sits at the top of the right column, above "Pool Plafond", and stays in the main form (`form="locationForm"`).
- "Pagina pubblica" card (saved locations only):
  - "Pagina attiva" checkbox and "Open page" link;
  - sections sortable by drag and drop (SortableJS, `POST /admin/locations/<id>/page/sections/reorder`, JSON `{order}`; sections of other locations are ignored);
  - "Add content row" (`POST /admin/locations/<id>/page/rows/new`), which opens the home row editor;
  - TinyMCE with one tab per language (`content_<lang>`), same configuration as `admin/page_edit.html`.
- Images:
  - uploaded from the editor (button, drag and drop, Ctrl+V) through `images_upload_handler` to `POST /admin/locations/<id>/page/upload-image`;
  - validated with `is_valid_product_image` and saved with `save_product_image` (longest side at most 1920 px, EXIF stripped, `.webp` twin) in `static/uploads/location/<id>/` with a random name;
  - response `{location: url}`; an invalid file gets 400;
  - below the editor, already uploaded images are inserted with one click.
- Location content rows: same editor as the home rows (`admin/home_content.py`).
  - A row with `location_id` requires `location.manage`; home rows still require `content.manage_home_sections` (`_check_row_permission`, otherwise 403).
  - "Go back" and deletion return to the location (`_row_back_url`).
  - Location rows do not appear in the home rows list.

## Public page

- URLs: `/it/location/<slug>` (`shop.location_page`) and `/en/location/<slug>` (`shop.location_page_en`). The parameter is named `location_slug`, so the it/en hreflang pair is automatic (`_twin_endpoint_alternates`). `location` is reserved among IT/EN slugs.
- Inactive page or unknown slug: 404.
- Content, in order:
  - H1 with the venue name;
  - the sections in the chosen order (text in the current language; rows through `partials/_content_row.html`, the same markup as the home, with the members/ticket audience filter);
  - "Events at this location" at the bottom (`events/_event_mini_card.html`).
- SEO: key `location_page:<id>` (`custom_page` variable category), editable in the "Pagine Location" card of the SEO editor. Sitemap: one it/en pair per active page in `/sitemap_pages.xml`.

## Main image (v1.114.0)

The first image in the location text (`first_content_image` in `location_page_service.py`, `data:` URIs skipped) is the main image: `og:image` / `twitter:image` of the public page (made absolute with `BASE_URL`; with no images the site default stays) and cover in the `/locations` list.

## Location page: bar and events (v1.114.2)

At the top, below the title, the same bar as the event detail (`events/_block_location.html` with `on_location_page`: name without a link to itself) with details and Google map ("Experience" consent, `partials/_map_consent_script.html`). "Events at this location": cards with a small poster (`cover_image`, an icon when missing), `events/_event_mini_card.html`. The bar no longer shows "None" when postcode, province or country are missing.

## Location list (v1.116.0)

`/it/locations`, `/en/locations` (`shop.locations_list`, template `locations/locations_list.html`, data from `locations_overview(lang)`): only locations with an active page, as blocks like the events page, with cover = first image of the text (otherwise an icon), name and city. Order: first locations with an ongoing or upcoming event, nearest first; then those with past events only, most recent first; last those with no events (alphabetical); only published, visible events count. Events are not shown here but on each location's own page. Bilingual page in `FIXED_LOCALIZED_PAGES` (hreflang, language switch) and in the sitemap (priority 0.6, excludable from Admin › SEO with the `locations_list` key, which also sets the meta).

History: from 17/10/2026 there were two trial variants, `/locations` as rows with a map and `/locations2` as blocks; the block one stayed, served at `/locations`; `/locations2` no longer exists.

## Menu, footer and event header

- `get_navbar_locations()` (context processor, memoised per request) returns the locations with an active page in alphabetical order.
- Navbar: "Location" button right after "Eventi" (`wo-nav-locations`) to the `/locations` list (up to v1.115.0 it was a dropdown with the single locations); absent when no location has an active page.
- Footer: one link per location after "Eventi".
- Event header (`events/_event_header.html`): when the location page is active, the venue name is a button to the location page; otherwise it stays plain text.

## Tests

`test/test_location_page_model.py`, `_admin.py`, `_upload.py`, `_rows.py`, `_public.py`, `_menu.py`.
