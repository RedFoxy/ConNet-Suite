# SEO: technical documentation

*[Leggi in italiano](README-SEO.md)*

## Index

1. [Overview](#overview)
2. [Customizable per-page meta tags](#customizable-per-page-meta-tags)
   - [`page_key` convention](#page_key-convention)
   - [Data model](#data-model)
   - [Resolution engine (`resolve_meta`)](#resolution-engine-resolve_meta)
   - [Available variables](#available-variables)
   - [Admin editor](#admin-editor)
   - [Integration in `base.html`](#integration-in-basehtml)
3. [Canonical and hreflang](#canonical-and-hreflang)
4. [XML Sitemap](#xml-sitemap)
5. [robots.txt](#robotstxt)
6. [llms.txt (GEO - citability for AI assistants)](#llmstxt-geo---citability-for-ai-assistants)
7. [JSON-LD structured data](#json-ld-structured-data)
8. [Open Graph and Twitter Card](#open-graph-and-twitter-card)
9. [Analytics (Google Analytics 4 / Microsoft Clarity)](#analytics-google-analytics-4--microsoft-clarity)
10. [Files involved](#files-involved)
11. [How to extend the SEO scope](#how-to-extend-the-seo-scope)
12. [Mistakes to avoid](#mistakes-to-avoid)

---

## Overview

The portal's SEO tools work on three levels:

| Level | What it covers | Editable by |
|---|---|---|
| **Per page** | Meta title/description, OG/Twitter, keywords, noindex, canonical override | Admin → **SEO** (permission `content.manage_seo`) |
| **Global** | robots.txt, extra sitemap URLs, social profiles (JSON-LD `sameAs`), intro/extra pages of `llms.txt` | Admin → Settings → **SEO** tab |
| **Automatic (not editable)** | Sitemaps generated from the DB, hreflang, self-referencing canonical, JSON-LD Organization/Event, noindex exclusion from the sitemap | None - computed on every request |

All three have a fallback: if a value has not been customized, the page shows a meta tag computed from the actual content. No public page is left without a title/description.

---

## Customizable per-page meta tags

### `page_key` convention

Every page in scope is identified by a `page_key` string, defined in `app/utils/seo_meta.py`:

| Category | `page_key` format | Example |
|---|---|---|
| Fixed page | literal value (15 pages, see `FIXED_PAGES`) | `home`, `contacts`, `public_rules`, `join_us` |
| Custom page (CMS) | `custom_page:<id>` | `custom_page:7` |
| Event - detail | `event:<id>` | `event:42` |
| Event - Participants sub-page | `event:<id>:participants` | `event:42:participants` |
| Event - Schedule sub-page | `event:<id>:schedule` | `event:42:schedule` |
| Public user profile | `user_profile_template` (**a single row shared by ALL users**) | `user_profile_template` |

The 15 fixed pages (`FIXED_PAGES` in `app/utils/seo_meta.py`):

| `page_key` | Page |
|---|---|
| `home` | Home |
| `contacts` | Contacts |
| `events_list` | Events List |
| `past_events_list` | Past Events |
| `locations_list` | Locations list |
| `cookie_policy` | Cookie Policy |
| `public_rules` | Rules |
| `support_page` | Support |
| `join_hub` | Join Us (hub page, `/en/join-us`) |
| `join_us` | Volunteers (form, `/en/volunteers`) |
| `join_dealers` | Dealer's Den |
| `join_panel` | Panel and Entertainment |
| `login` | Log in |
| `register` | Sign up |
| `reset_request` | Password recovery |

The public user profile uses a shared template: there is no per-user editor, so the customization applies to every public showcase. Only `{Nome utente}` changes, substituted per rendered row (see [Available variables](#available-variables)).

### Data model

Two tables in `app/models/cms.py`, described in detail in [`README-DATABASE_EN.md`](README-DATABASE_EN.md#page_seo_meta):

- `page_seo_meta`, per `page_key` + `lang`: `title_template`, `description_template`, `social_title_template`, `social_description_template`, `keywords_template`. No rows are pre-created: a missing row or an empty field means the automatic behavior is used.
- `page_seo_settings`, per `page_key` and not per language, because `noindex`/`canonical_override` cannot be split by language on the same page: `noindex` (bool), `canonical_override` (manual URL).

### Resolution engine (`resolve_meta`)

`app/utils/seo_meta.py` exports `resolve_meta(page_key, lang, default_title, default_description, **context)`, the single entry point used by the views in scope. It returns a `SeoMetaResult` (namedtuple) with: `title`, `description`, `social_title`, `social_description`, `keywords`, `noindex`, `canonical_override`.

For each text field:

1. Does a `page_seo_meta` row exist for that `page_key` + `lang` with the field filled in? → variable substitution on the saved template.
2. Otherwise → the default computed by the view (`default_title`/`default_description`, already present on every page).

When not filled in, `social_title`/`social_description` fall back to the `title`/`description` already resolved in the previous step, not to the raw default.

Pages out of scope (not yet connected to `resolve_meta`) still get a neutral `meta_seo` (`DEFAULT_META_SEO`) from the `inject_meta_seo()` context processor in `app/__init__.py`. This lets `base.html` use `meta_seo.*` on every page of the site without checks, including pages not yet wired to the engine.

### Available variables

`AVAILABLE_VARIABLES` in `app/utils/seo_meta.py` defines, per `page_key` category, which placeholders are valid:

| Category | Variables |
|---|---|
| `fixed` | `{Nome sito}`, `{Titolo pagina}` |
| `custom_page` | `{Nome sito}`, `{Titolo pagina}` |
| `event` | `{Nome sito}`, `{Titolo pagina}`, `{Anno evento}`, `{Città evento}`, `{Data evento}` |
| `user_profile` | `{Nome sito}`, `{Titolo pagina}`, `{Nome utente}` |

Substitution rule (`_substitute()`):

- A placeholder that applies to the page but has no data available (e.g. `{Città evento}` on an event without a location) becomes an empty string.
- A placeholder that does not apply to the page category (e.g. `{Nome utente}` written by mistake on a fixed page) stays as literal text and is not removed, so a typo in the admin editor shows up immediately in the preview.

### Admin editor

Section **Admin → Home & Page → SEO**, dedicated permission `content.manage_seo` (in `init-setup.py:PERMISSIONS`, assigned to the `Direttivo` role).

- `admin.seo_list` (`GET /admin/seo`): list grouped by category (fixed pages, Custom Pages, Events with the 3 sub-entries each, user profile template).
- `admin.seo_edit` (`GET/POST /admin/seo/edit/<page_key>`): editor with IT/EN tabs, one field for each of the 5 per-language text overrides, clickable badges with the variables available for that category, indicative character counter, `noindex` field (checkbox) and `canonical_override` (free URL).
- `_page_key_exists(page_key)` checks the incoming `page_key` against the entities that exist (whitelist, never an unvalidated direct query). A malformed `page_key` or one referring to a non-existent id returns `404`, not a server error.

### Integration in `base.html`

Every view in scope calls `resolve_meta(...)` and passes the result to the template as the `meta_seo` variable. `base.html` uses it for:

- `<title>` and `<meta name="description">` (in the respective `{% block %}` of each page, when the view uses `meta_seo.title`/`meta_seo.description` instead of the static default).
- `<meta name="robots" content="noindex">` if `meta_seo.noindex` is true.
- `<meta name="keywords">` if `meta_seo.keywords` is filled in.
- `og:title`/`twitter:title` → `meta_seo.social_title` with fallback to `self.title()`.
- `og:description`/`twitter:description` → `meta_seo.social_description` with fallback to `self.meta_description()`.
- The canonical/hreflang block (see next section).

---

## Canonical and hreflang

`base.html` picks, with a single `{% if / elif / else %}` block, which canonical and which `hreflang` to emit, in this priority order:

1. **`meta_seo.canonical_override` set** → a single `<link rel="canonical">` to the manual URL and **no** `<link rel="alternate" hreflang="...">`. A manual canonical intentionally disables the automatic hreflang on that page, because the two declarations would contradict each other: Google would read both "this is an alternate language of that page" and "the canonical content is elsewhere" on the same page.
2. **Bilingual page with a distinct URL per language** (e.g. Contacts, Rules, Dealer's Den; see `get_localized_alternates()`) → canonical to the variant in the active language, plus `hreflang="it"`/`hreflang="en"`/`hreflang="x-default"` pointing to the two URL pairs, the same pairs emitted in `sitemap_pages.xml`. Since 06/10/2026 `x-default` points to the EN version; on single-URL pages `x-default` is `?lang=en`.
Bilingual pairs (`localized_alternates`): `FIXED_LOCALIZED_PAGES` registry, event pages with translated slug (`_EVENT_PAGE_ENDPOINTS`, including the user-area pages: cart, rooms, badges, survey, which keep order code and cart id), custom pages, and for every other twin route `<endpoint>`/`<endpoint>_en` the same parameters (`_twin_endpoint_alternates`: events list with year, password reset, order detail). `test/test_localized_alternates_audit.py` checks that every `/it/` and `/en/` route has its pair.

3. **Non-bilingual page** → self-referencing canonical on the current URL, hreflang `it`, `en` and `x-default` all pointing to the same URL of the page. No main public page falls in this case today: Home, Events List and the fixed pages are bilingual; the home has been since 05/10/2026 with `/it/` and `/en/`, and `/` also declares those alternates. Since 07/10/2026 `?lang=it`/`?lang=en` are no longer used, because scanners flagged them as parameterized URLs. This case covers e.g. the public profiles `/user/<name>`.
   - Public profile slugs (`username_url_slug`, `user_for_profile_slug` in `app/utils/validators.py`): lowercase, `-` instead of spaces and `_`; if several usernames share the same slug the first registered keeps it, the following ones get `_1`, `_2`… (v1.107.1). The exact username is still accepted for legacy links.

---

### Link language for the visitor

The language of generated links (`page_url()`, `CustomPage.public_url()`, translated model names) is `session['language']`. It is set on the first request of an anonymous session by the `ensure_session_language` `before_request` (`app/__init__.py`) via `browser_language()` (`app/utils/routing.py`):

| Accept-Language | Language |
| --- | --- |
| supported language (`it`, `en`) | the browser's |
| other language (e.g. `de`, `fr`) | `en` |
| missing (crawlers) | `it` (`DEFAULT_URL_LANG`) |

- Logged-in user: profile language (written to the session by `get_locale()`); when the session is empty `page_url()` falls back to `initial_session_language()` (profile, then browser).
- An explicitly opened `/it/...` or `/en/...` URL sets the URL language (anonymous user).
- `get_locale()` uses the same `browser_language()` as its last fallback.
- Login required (`@login_required`): `unauthorized_handler` redirects to the login page in the session language (`/en/login`), not to the fixed `login_view` `/it/accedi`.
- The events list is linked with `page_url('shop.events_list')`, never with `url_for('shop.events_list')` (which always gives `/it/eventi`).
- Old paths without a language (`/auth/login`, `/events`, `/contatti`, `/orders/detail/<uid>`...) and old slugs with the language in the address (`/en/chi-siamo`, `/it/professionisti`): the `*_legacy_redirect` views keep their IT destination and the `localize_legacy_redirects` `after_request` (→ `localize_legacy_redirect()` / `path_in_language()` in `app/utils/routing.py`) translates it into the language picked by `legacy_redirect_language()`. Order: `?lang=` (an unsupported language counts as `en`, or `it` if English is not configured), the old address's own language if it has one, session, the logged-in user's profile preference, Accept-Language, `it`. Other query parameters are kept; `lang` is dropped when the language ends up in the destination prefix. Status: 302 + `Cache-Control: private, no-store` for browsers (the destination depends on the language and a 301 would stay cached), 301 for clients without Accept-Language (crawlers), to IT unless `?lang=` is given; `Vary: Accept-Language, Cookie`. Tests in `test/test_legacy_redirect_language.py` (v1.138.1).
- No dedicated language cookie (maintainer decision, 2026-10-09: no new cookies without consent). The language lives only in `session['language']`; once the session ends the browser language applies again.
- A `/it/...` or `/en/...` URL opened by an anonymous visitor changes the session language ("the address rules", rule of 2026-10-01).

## XML Sitemap

Two-level index, all routes in `app/blueprints/shop/seo.py`:

| Route | Content |
|---|---|
| `GET /sitemap_index.xml` (`shop.sitemap_index`) | `<sitemapindex>` listing the three sitemaps below - the only URL to register in Google Search Console (since 16/10/2026, v1.109.0; previously `/sitemap.xml`) |
| `GET /sitemap.xml` (`shop.sitemap_legacy`) | 301 redirect to `/sitemap_index.xml` for already registered addresses |
| `GET /sitemap_pages.xml` (`shop.sitemap_pages_xml`) | Home, Events List, the 7 bilingual fixed pages with SEO priority ("Join Us" only when at least one application page is enabled), all active Custom Pages with IT **and** EN translation, plus extra URLs from `SEO_SITEMAP_EXTRA_URLS` |
| `GET /sitemap_events.xml` (`shop.sitemap_events_xml`) | Every active/visible event with its 3 public sub-pages (detail, Participants, Schedule), it/en hreflang pair for each |
| `GET /sitemap_users.xml` (`shop.sitemap_users_xml`) | Public user showcases (`show_in_public_list=True`, approved profile, public name filled in) |

Rules common to `sitemap_pages_xml`/`sitemap_events_xml`:

- Exact match per language: a page or event with an IT translation but no EN one does not generate an hreflang pair (no row towards a slug that would answer `404`). Only the IT variant appears, if present, otherwise no entry.
- SEO exclusion: `excluded_from_sitemap_page_keys()` (`app/utils/seo_meta.py`) collects the `page_key`s with `noindex=True` or `canonical_override` set in `page_seo_settings`; both `sitemap_pages_xml` and `sitemap_events_xml` skip the entire it/en pair of that `page_key` before inserting it into the XML. For events the exclusion works per sub-page: you can exclude only `event:<id>:participants` and leave detail and Schedule indexed.
- Format compliant with `sitemaps.org/schemas/sitemap/0.9` with the `xhtml` namespace for `<xhtml:link rel="alternate" hreflang="...">`.
- Each entry has the same alternates as the page `<head>`: `it`, `en` and `x-default` on the EN version (since 27/10/2026, v1.139.1). Events List is a pair, `/it/eventi` and `/en/events`. The home appears once, as `/`, because `/it/` and `/en/` declare `/` as canonical; its alternates are `/it/`, `/en/` and `x-default` `/en/`.

---

## robots.txt

Route `GET /robots.txt` (`shop.robots_txt`). The content is built on three levels:

1. **Kill-switch `SEO_ROBOTS_NOINDEX_SITE`** (`AppSetting`, bool, default `False`): when active, the content is always `User-agent: * / Disallow: /` and every other setting is ignored. It keeps development/staging environments out of search engines. The same setting adds the `X-Robots-Tag: noindex, nofollow, noarchive` header on every response of the app (`app/__init__.py`, `after_request`), because `robots.txt` alone does not prevent indexing of URLs already linked elsewhere.
2. **Free content `SEO_ROBOTS_CONTENT`** (`AppSetting`, editable from Admin → Settings → SEO tab): the admin writes, edits or removes any directive (`User-agent`, `Allow`, `Disallow`, etc.), with no restrictions on pre-existing lines.
3. **`Sitemap:` line**: always handled automatically with the absolute URL generated by `url_for` and appended at the end, after removing any `Sitemap:` lines already present in the admin content so it is not duplicated.

---

## App manifest (`/manifest.webmanifest`)

Route `GET /manifest.webmanifest` (`shop.web_manifest`), public, `application/manifest+json` JSON with `Cache-Control: public, max-age=3600`. Replaces the old static file (with an empty `name`). Icons point to `/static/favicons/android-chrome-*.png`. The `/site.webmanifest` path is not used: nginx serves it as a root static file and the request never reaches Flask. Linked from `base.html` and `base_admin.html` via `url_for('shop.web_manifest')`.

- `name`: `PWA_APP_NAME`; if empty, `ISSUER_NAME`; if that is empty too, `ConNet Suite`.
- `short_name`: `PWA_SHORT_NAME`; if empty, the app name cut to its first 12 characters (trailing spaces removed).
- Fixed values: icons `/android-chrome-192x192.png` and `/android-chrome-512x512.png`, `theme_color`/`background_color` `#121212`, `display` `standalone`, `start_url` `/`.
- The `PWA_APP_NAME` and `PWA_SHORT_NAME` settings (`AppSetting`, seeded in `init-setup.py`) are edited in Admin → SEO → SEO settings, **App (manifest)** section. After the deploy that introduces them, run `init-setup.py` to make the entries appear.

---

## llms.txt (GEO - citability for AI assistants)

Route `GET /llms.txt` (`shop.llms_txt`), in Markdown format, meant for AI assistants (Generative Engine Optimization) more than for traditional search engines. The content is generated automatically:

- Organization name (`ISSUER_NAME`) and introductory paragraph, customizable with `SEO_LLMS_INTRO` (`AppSetting`); without it a generic default text is used.
- Excerpt of the "About us" page (if present), stripped of HTML and truncated to 500 characters at a whole-word boundary.
- "Main pages" list: Home, Events, Rules, Contacts, Join Us, Become a volunteer, Dealer's Den, Panel and Entertainment, Cookie Policy.
- Extra pages configurable with `SEO_LLMS_EXTRA_PAGES` (`AppSetting`, one line per page, format `Titolo | percorso-o-URL | descrizione (opzionale)`), to add pages the automatic generator does not know about without touching the code.
- All active Custom Pages (except "About us", already summarized above).
- All active/visible events with their dates.

---

## JSON-LD structured data

Two markups, injected as `<script type="application/ld+json">`:

- **`schema.org/NGO`** (global, `app/__init__.py:inject_organization_jsonld`, on every page via `base.html`): name, URL, logo, address (from the `ISSUER_*` fields) and `sameAs` from `SEO_ORGANIZATION_SAME_AS`. `sameAs` contains every configured social profile, regardless of the footer flags. `SEO_ORGANIZATION_SAME_AS` is an `AppSetting` with a structured editor at `Admin > SEO > Social`: one row per link, with optional URL, bilingual label and icon, reorderable via drag&drop (see below). It is read through `get_social_link_entries()` (`app/utils/social_icons.py`), which the public `/contatti` page and the site-wide footer also use, so the three consumers share the same parsing logic.
- **`schema.org/Event`** (event detail page only, `_build_event_jsonld()` in `app/blueprints/shop/helpers.py`): name, description, start/end dates, location (with structured address), organizer, cover image and an `Offer` for each active ticket type (price, EUR currency, `InStock`/`SoldOut` availability).

### `SEO_ORGANIZATION_SAME_AS` format

Since 2026-09-21 the value is JSON (`value_type='json'`, `SettingsService`): a list of `{url, label_it, label_en, icon_class, icon_image_url, icon_color, show_in_footer, hide_footer_label, hide_contact_label}`, one per row. `icon_class`/`icon_image_url` are optional: if absent, the icon is the one detected from the domain (`detect_social_platform`, `app/utils/social_icons.py`); if present they replace only the icon. When both are set, `icon_image_url` wins (the renderer shows an `<img>` instead of a CSS icon).

Icon color (`icon_color`, 2026-09-22): replaces the brand color detected from the domain, or the grey fallback if the domain isn't recognized. In the admin editor the color picker starts from the color currently in use (detected or fallback), so staff see what already appears on the site. Applies wherever the icon is shown (`/contatti`, site-wide footer).

Bilingual label (`label_it`/`label_en`, 2026-09-22): picked for the active language by `resolve_social_label()`. If one of the two is empty the other is used; if both are missing the platform name detected from the domain is shown. Used by both `/contatti` and the footer.

Social links in the footer (`show_in_footer`/`hide_footer_label`, 2026-09-22): `show_in_footer` (default `False`) controls only visibility in the footer shared by every page (`base.html`, `inject_footer_social_links` context processor in `app/__init__.py`). `/contatti` and the `sameAs` JSON-LD always show/use all configured social links, whatever the flag says. `hide_footer_label` (default `False`) hides the visible label only in the footer (icon only), keeping it as a `title` for screen readers.

Label on /contatti (`hide_contact_label`, 2026-09-22): like `hide_footer_label`, but for the `/contatti` page. The two flags are independent: a row can hide the label in one place and show it in the other. Neither touches the `sameAs` JSON-LD, which never shows labels.

**Known limitation**: the global CSP (`img-src 'self' data: blob: ...`, `app/__init__.py:_CSP_POLICY`) blocks loading images from external domains. The block happens only in the browser, with no server error, so `icon_image_url` only works for images hosted on the portal's own domain. The maintainer decided not to widen the CSP (2026-09-21); the field stays in the editor with a note in the UI. For this reason `icon_image_url` also accepts a relative path (e.g. `/static/images/icons/tumblr.png`, 2026-09-22) in addition to an absolute URL, which is handy for an image uploaded among the site's static files. The value is not normalized or validated: it goes as-is into the `src` attribute and the browser resolves it against the current domain.

Backward compatibility: the old text format (one URL per line, optional `URL | Label` syntax) stays readable through the same helper (`get_social_link_entries()`) until staff save at least once from the new editor, so no manual data migration is needed. A row in the old format doesn't distinguish language: the same `custom_label` ends up in both `label_it` and `label_en`, `icon_color` stays `None` (detected color), and `show_in_footer`/`hide_footer_label`/`hide_contact_label` stay `False` (unchanged behavior).

---

## Open Graph and Twitter Card

Emitted in `base.html` on every page: `og:site_name`, `og:type`, `og:locale` (from the active language), `og:url`, `og:title`, `og:description`, `og:image` (default the site logo, overridable per page with `{% block og_image %}`); `twitter:card` (`summary_large_image`), `twitter:url`, `twitter:title`, `twitter:description`, `twitter:image`.

`og:title`/`twitter:title` and `og:description`/`twitter:description` share the same value (`meta_seo.social_title`/`meta_seo.social_description`). There are no separate variants for Facebook/X: duplicating the fields in the admin editor would bring no practical benefit.

---

## Analytics (Google Analytics 4 / Microsoft Clarity)

Both load only when two independent checks pass:

1. An `AppSetting` with the identifier (`GA4_MEASUREMENT_ID`, `CLARITY_PROJECT_ID`). If it is empty the script is not emitted in the markup, whatever the consent.
2. Cookie consent for the "Measurement" category (`window.WOConsent.has('measurement')`). The granular consent mechanism is described in [`README-COOKIES_EN.md`](README-COOKIES_EN.md).

The consent system is not repeated here: to add a new measurement tool, or to understand how and when the scripts start, see `README-COOKIES_EN.md`.

---

## Files involved

| File | Role |
|---|---|
| `app/utils/seo_meta.py` | Resolution engine (`resolve_meta`), `page_key` convention, available variables, sitemap exclusion |
| `app/models/cms.py` | `PageSeoMeta`, `PageSeoSettings` models |
| `app/blueprints/admin/seo.py` | `admin.seo_list`/`admin.seo_edit` routes |
| `app/templates/admin/seo_list.html`, `admin/seo_edit.html` | Admin editor UI |
| `app/templates/base.html` | Canonical/hreflang, robots/keywords, OG/Twitter, JSON-LD Organization, GA4/Clarity |
| `app/blueprints/shop/seo.py` | Public routes: `robots_txt`, `sitemap_index`, `sitemap_pages_xml`, `sitemap_events_xml`, `sitemap_users_xml`, `llms_txt` |
| `app/blueprints/shop/helpers.py`, `app/blueprints/shop/pages.py` | `_build_event_jsonld` (helpers), `resolve_meta` wiring on fixed/custom/event pages |
| `app/blueprints/volunteer.py`, `dealer.py`, `panel.py` | `resolve_meta` wiring on their respective public application pages |
| `app/__init__.py` | `inject_meta_seo()` (neutral default out of scope), `inject_organization_jsonld()` |
| `init-setup.py` | `content.manage_seo` permission, SEO `AppSetting`s (`SEO_ROBOTS_*`, `SEO_SITEMAP_EXTRA_URLS`, `SEO_ORGANIZATION_SAME_AS`, `SEO_LLMS_*`, `GA4_MEASUREMENT_ID`, `CLARITY_PROJECT_ID`) |
| `test/test_seo_meta_*.py`, `test/test_sitemap_seo_exclusion.py`, `test/test_admin_seo.py` | Dedicated test suite |

---

## How to extend the SEO scope

To connect a page not yet in scope to the customizable meta system:

1. Choose a `page_key` that follows the existing convention (see [`page_key` convention](#page_key-convention)). If it introduces a new page category, add the branch in `page_key_category()` and the entry in `AVAILABLE_VARIABLES` (`app/utils/seo_meta.py`).
2. In the view, import and call `resolve_meta(page_key, current_meta_lang(), default_title, default_description, **context)`, passing in `context` only the values that `_build_variables()` expects for that category (`event=`, `profile=`, `page_title=`).
3. Pass the result to the template as `meta_seo=meta_seo`. `base.html` uses it on its own for canonical/hreflang/robots/OG/Twitter, with no further changes.
4. If the page must also go into the sitemap, add its entry in `sitemap_pages_xml()`/`sitemap_events_xml()` and keep the `excluded_from_sitemap_page_keys()` check already present in those loops.
5. If the page belongs to a new "list" category (not a single record), consider whether a dedicated editor is needed in `admin/seo_list.html` to list its instances, following the Custom Pages/Events model.

---

## Mistakes to avoid

- Do not recompute `title`/`description` bypassing `resolve_meta()` in a view already in scope. The automatic fallback goes to `resolve_meta` as `default_title`/`default_description` and is never replaced with a direct `render_template(title=...)`: in that case the admin override for that page would have no effect.
- Do not set `canonical_override` without taking into account that it disables the automatic hreflang on the same page. This is an intentional trade-off (the two declarations would contradict each other) and should not be "fixed" by re-enabling both.
- Do not add a new page to the sitemaps without the `excluded_from_sitemap_page_keys()` check. A page that skips it would appear in the sitemap even with `noindex`/`canonical_override` set from the admin editor, contradicting its own `<head>`.
- Do not treat an unreplaced placeholder in the admin editor as an engine bug. If it does not apply to the page's category it stays literal on purpose (see [Available variables](#available-variables)), as a visible signal for staff.
- Do not duplicate the cookie consent logic for a new analytics tool. Follow the two-independent-checks pattern (`AppSetting` + `WOConsent.has('measurement')`) described in `README-COOKIES_EN.md`, always with both.
- Do not validate a `page_key` taken from the admin URL with an unprotected direct query. Use or extend `_page_key_exists()` (whitelist): a malformed `page_key` must give `404`, not a server error.

- **Home canonical (06/10/2026)**: `/`, `/it/` and `/en/` always declare canonical `https://wildout.eu/` (maintainer's choice). Known effect: Google treats `/it/` and `/en/` as copies of `/` and indexes only `/`, which is served in Italian to crawlers without a language.
