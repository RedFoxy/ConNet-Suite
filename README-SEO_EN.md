# SEO - Technical Documentation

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

The portal exposes a set of SEO tools acting on three distinct levels:

| Level | What it covers | Editable by |
|---|---|---|
| **Per page** | Meta title/description, OG/Twitter, keywords, noindex, canonical override | Admin → **SEO** (permission `content.manage_seo`) |
| **Global** | robots.txt, extra sitemap URLs, social profiles (JSON-LD `sameAs`), intro/extra pages of `llms.txt` | Admin → Settings → **SEO** tab |
| **Automatic (not editable)** | Sitemaps generated from the DB, hreflang, self-referencing canonical, JSON-LD Organization/Event, noindex exclusion from the sitemap | None - computed on every request |

All three share the same principle, **safe fallback**: if a value has not been customized, the page still shows a meta tag computed from the actual content. There is no public page without a title/description.

---

## Customizable per-page meta tags

### `page_key` convention

Every page in scope is identified by a `page_key` string, defined in `app/utils/seo_meta.py`:

| Category | `page_key` format | Example |
|---|---|---|
| Fixed page | literal value (9 pages, see `FIXED_PAGES`) | `home`, `contacts`, `public_rules`, `join_us` |
| Custom page (CMS) | `custom_page:<id>` | `custom_page:7` |
| Event - detail | `event:<id>` | `event:42` |
| Event - Participants sub-page | `event:<id>:participants` | `event:42:participants` |
| Event - Schedule sub-page | `event:<id>:schedule` | `event:42:schedule` |
| Public user profile | `user_profile_template` (**a single row shared by ALL users**) | `user_profile_template` |

The 9 fixed pages (`FIXED_PAGES` in `app/utils/seo_meta.py`):

| `page_key` | Page |
|---|---|
| `home` | Home |
| `contacts` | Contacts |
| `events_list` | Events List |
| `past_events_list` | Past Events |
| `cookie_policy` | Cookie Policy |
| `public_rules` | Rules |
| `join_us` | Join Us |
| `join_dealers` | Dealer's Den |
| `join_panel` | Panel and Entertainment |

The public user profile uses a **shared template**: there is no per-user editor, so the customization applies identically to all public showcases. Only `{Nome utente}` changes, substituted per rendered row (see [Available variables](#available-variables)).

### Data model

Two tables in `app/models/cms.py`, documented in detail in [`README-DATABASE_EN.md`](README-DATABASE_EN.md#page_seo_meta):

- **`page_seo_meta`** - per `page_key` + `lang`: `title_template`, `description_template`, `social_title_template`, `social_description_template`, `keywords_template`. No pre-created row: absence of a row, or an empty field, means "use the automatic behavior".
- **`page_seo_settings`** - per `page_key` (not per language, `noindex`/`canonical_override` are not concepts divisible per language on the same page): `noindex` (bool), `canonical_override` (manual URL).

### Resolution engine (`resolve_meta`)

`app/utils/seo_meta.py` exports `resolve_meta(page_key, lang, default_title, default_description, **context)`, the single entry point used by every view in scope. It returns a `SeoMetaResult` (namedtuple) with: `title`, `description`, `social_title`, `social_description`, `keywords`, `noindex`, `canonical_override`.

Resolution logic, for each text field:

1. Does a `page_seo_meta` row exist for that `page_key` + `lang` with the field filled in? → variable substitution on the saved template.
2. Otherwise → the default value computed by the view (`default_title`/`default_description`, already present today on every page).

`social_title`/`social_description` fall back, when not filled in, to the `title`/`description` already resolved in the previous step - not to the raw default.

Pages **out of scope** (not yet connected to `resolve_meta`) still get a neutral `meta_seo` (`DEFAULT_META_SEO`), passed by the `inject_meta_seo()` context processor in `app/__init__.py`. That way `base.html` can reference `meta_seo.*` without checks on every page of the site, including ones not yet wired to the engine.

### Available variables

`AVAILABLE_VARIABLES` in `app/utils/seo_meta.py` defines, per `page_key` category, which placeholders are valid:

| Category | Variables |
|---|---|
| `fixed` | `{Nome sito}`, `{Titolo pagina}` |
| `custom_page` | `{Nome sito}`, `{Titolo pagina}` |
| `event` | `{Nome sito}`, `{Titolo pagina}`, `{Anno evento}`, `{Città evento}`, `{Data evento}` |
| `user_profile` | `{Nome sito}`, `{Titolo pagina}`, `{Nome utente}` |

Substitution rule (`_substitute()`):

- A placeholder **applicable to the page but with no data available** (e.g. `{Città evento}` on an event without a location) is replaced with an empty string.
- A placeholder **not applicable to the page category** (e.g. `{Nome utente}` written by mistake on a fixed page) stays as **literal text**, it is not silently removed - so a typo in the admin editor is visible at a glance in the preview.

### Admin editor

Section **Admin → Home & Page → SEO**, dedicated permission `content.manage_seo` (in `init-setup.py:PERMISSIONS`, assigned to the `Direttivo` role).

- `admin.seo_list` (`GET /admin/seo`) - list grouped by category (fixed pages, Custom Pages, Events with the 3 sub-entries each, user profile template).
- `admin.seo_edit` (`GET/POST /admin/seo/edit/<page_key>`) - editor with IT/EN tabs, one field for each of the 5 per-language text overrides, clickable badges with the variables available for that category, indicative character counter, `noindex` field (checkbox) and `canonical_override` (free URL).
- `_page_key_exists(page_key)` validates the incoming `page_key` against the entities that actually exist (whitelist, never an unvalidated direct query) - a malformed `page_key` or one referring to a non-existent id returns `404`, not a server error.

### Integration in `base.html`

Every view in scope calls `resolve_meta(...)` and passes the result to the template as the `meta_seo` variable. `base.html` consumes it for:

- `<title>` and `<meta name="description">` (in the respective `{% block %}` of each page, when the view chooses to use `meta_seo.title`/`meta_seo.description` instead of the static default).
- `<meta name="robots" content="noindex">` if `meta_seo.noindex` is true.
- `<meta name="keywords">` if `meta_seo.keywords` is filled in.
- `og:title`/`twitter:title` → `meta_seo.social_title` with fallback to `self.title()`.
- `og:description`/`twitter:description` → `meta_seo.social_description` with fallback to `self.meta_description()`.
- The canonical/hreflang block (see next section).

---

## Canonical and hreflang

`base.html` decides with a single `{% if / elif / else %}` block which canonical and which `hreflang` to emit, in this priority order:

1. **`meta_seo.canonical_override` set** → a single `<link rel="canonical">` towards the manual URL, **no** `<link rel="alternate" hreflang="...">` is emitted. Setting a manual canonical deliberately disables the automatic hreflang on that page: the two declarations would otherwise contradict each other (Google would read "this is an alternate language of that page" and "the canonical content is elsewhere" on the same page).
2. **Bilingual page with a distinct URL per language** (e.g. Contacts, Rules, Dealer's Den - see `get_localized_alternates()`) → canonical towards the variant in the active language, plus `hreflang="it"`/`hreflang="en"`/`hreflang="x-default"` (the latter towards the IT version) towards the two pairs of URLs - the same pairs emitted in `sitemap_pages.xml`.
3. **Non-bilingual page** (e.g. Home, Events List - language change only via session/query string) → self-referencing canonical on the current URL, with legacy hreflang via `?lang=it`/`?lang=en`.

---

## XML Sitemap

Two-level index, all routes in `app/blueprints/shop.py`:

| Route | Content |
|---|---|
| `GET /sitemap.xml` (`shop.sitemap_index`) | `<sitemapindex>` listing the three sitemaps below - the only URL to register in Google Search Console |
| `GET /sitemap_pages.xml` (`shop.sitemap_pages_xml`) | Home, Events List, the 6 bilingual fixed pages with SEO priority, all active Custom Pages with IT **and** EN translation, plus extra URLs from `SEO_SITEMAP_EXTRA_URLS` |
| `GET /sitemap_events.xml` (`shop.sitemap_events_xml`) | Every active/visible event with its 3 public sub-pages (detail, Participants, Schedule), it/en hreflang pair for each |
| `GET /sitemap_users.xml` (`shop.sitemap_users_xml`) | Public user showcases (`show_in_public_list=True`, approved profile, public name filled in) |

Rules common to `sitemap_pages_xml`/`sitemap_events_xml`:

- **Exact match per language**: a page/event with an IT translation but no EN one does not generate an hreflang pair (no row towards a slug that would resolve with `404`) - only the IT variant appears, if present, or no entry.
- **SEO exclusion**: `excluded_from_sitemap_page_keys()` (`app/utils/seo_meta.py`) collects the set of `page_key`s with `noindex=True` or `canonical_override` set in `page_seo_settings`, and both `sitemap_pages_xml` and `sitemap_events_xml` skip the entire it/en pair of that `page_key` before inserting it into the XML. For events the exclusion is granular per sub-page: it is possible to exclude only `event:<id>:participants` while leaving detail and Schedule indexed.
- Format compliant with `sitemaps.org/schemas/sitemap/0.9` with the `xhtml` namespace for `<xhtml:link rel="alternate" hreflang="...">`.

---

## robots.txt

Route `GET /robots.txt` (`shop.robots_txt`). Content composed on three levels:

1. **Kill-switch `SEO_ROBOTS_NOINDEX_SITE`** (`AppSetting`, bool, default `False`): if active, the content unconditionally becomes `User-agent: * / Disallow: /`, ignoring any other configuration. It exists to keep development/staging environments out of search engines. The same setting adds the `X-Robots-Tag: noindex, nofollow, noarchive` header on **every response** of the app (`app/__init__.py`, `after_request`): `robots.txt` alone is not enough, since it does not prevent indexing of URLs already linked elsewhere.
2. **Free content `SEO_ROBOTS_CONTENT`** (`AppSetting`, editable from Admin → Settings → SEO tab): the admin writes/edits/removes any directive freely (`User-agent`, `Allow`, `Disallow`, etc.), with no restrictions on pre-existing lines.
3. **`Sitemap:` line**: always handled automatically with the absolute URL generated by `url_for`, appended at the end after removing any `Sitemap:` lines already present in the admin content (to avoid duplicating it).

---

## llms.txt (GEO - citability for AI assistants)

Route `GET /llms.txt` (`shop.llms_txt`), Markdown format designed to be read by AI assistants (Generative Engine Optimization) rather than traditional search engines. Content generated automatically:

- Organization name (`ISSUER_NAME`) and introductory paragraph - customizable with `SEO_LLMS_INTRO` (`AppSetting`), otherwise a generic default claim.
- Excerpt of the "About us" page (if present), cleaned of HTML and truncated to 500 characters at a whole-word boundary.
- "Main pages" list: Home, Events, Rules, Contacts, Join Us, Dealer's Den, Panel and Entertainment, Cookie Policy.
- Extra pages configurable with `SEO_LLMS_EXTRA_PAGES` (`AppSetting`, one line per page, format `Titolo | percorso-o-URL | descrizione (opzionale)`) - to add any page the automatic generator does not know about, without touching the code.
- All active Custom Pages (except "About us", already summarized above).
- All active/visible events with their dates.

---

## JSON-LD structured data

Two distinct markups, injected as `<script type="application/ld+json">`:

- **`schema.org/NGO`** (global, `app/__init__.py:inject_organization_jsonld`, injected on every page via `base.html`): name, URL, logo, address (from the `ISSUER_*` fields) and `sameAs` (social profiles) from `SEO_ORGANIZATION_SAME_AS` (`AppSetting`, one URL per line, with an optional custom label in the format `URL | Testo`).
- **`schema.org/Event`** (event detail page only, `_build_event_jsonld()` in `app/blueprints/shop.py`): name, description, start/end dates, location (with structured address), organizer, cover image and an `Offer` for each active ticket type (price, EUR currency, `InStock`/`SoldOut` availability).

---

## Open Graph and Twitter Card

Emitted in `base.html` on every page: `og:site_name`, `og:type`, `og:locale` (from the active language), `og:url`, `og:title`, `og:description`, `og:image` (default the site logo, overridable per page with `{% block og_image %}`); `twitter:card` (`summary_large_image`), `twitter:url`, `twitter:title`, `twitter:description`, `twitter:image`.

`og:title`/`twitter:title` and `og:description`/`twitter:description` share the same value (`meta_seo.social_title`/`meta_seo.social_description`). There are no separate variants for Facebook/X: duplicating the fields in the admin editor would bring no real practical benefit, so it was left out.

---

## Analytics (Google Analytics 4 / Microsoft Clarity)

Both conditioned on **two independent checks, both mandatory**:

1. An `AppSetting` providing the identifier (`GA4_MEASUREMENT_ID`, `CLARITY_PROJECT_ID`) - if empty the script is not even emitted in the markup, regardless of consent.
2. Cookie consent for the "Measurement" category (`window.WOConsent.has('measurement')`) - see [`README-COOKIES_EN.md`](README-COOKIES_EN.md) for the full granular consent mechanism.

The detail of the consent system is not repeated here: to add a new measurement tool, or to understand how and when the scripts start, see `README-COOKIES_EN.md`.

---

## Files involved

| File | Role |
|---|---|
| `app/utils/seo_meta.py` | Resolution engine (`resolve_meta`), `page_key` convention, available variables, sitemap exclusion |
| `app/models/cms.py` | `PageSeoMeta`, `PageSeoSettings` models |
| `app/blueprints/admin/seo.py` | `admin.seo_list`/`admin.seo_edit` routes |
| `app/templates/admin/seo_list.html`, `admin/seo_edit.html` | Admin editor UI |
| `app/templates/base.html` | Canonical/hreflang, robots/keywords, OG/Twitter, JSON-LD Organization, GA4/Clarity |
| `app/blueprints/shop.py` | Public routes: `robots_txt`, `sitemap_index`, `sitemap_pages_xml`, `sitemap_events_xml`, `sitemap_users_xml`, `llms_txt`, `_build_event_jsonld`, `resolve_meta` wiring on fixed/custom/event pages |
| `app/blueprints/volunteer.py`, `dealer.py`, `panel.py` | `resolve_meta` wiring on their respective public application pages |
| `app/__init__.py` | `inject_meta_seo()` (neutral default out of scope), `inject_organization_jsonld()` |
| `init-setup.py` | `content.manage_seo` permission, SEO `AppSetting`s (`SEO_ROBOTS_*`, `SEO_SITEMAP_EXTRA_URLS`, `SEO_ORGANIZATION_SAME_AS`, `SEO_LLMS_*`, `GA4_MEASUREMENT_ID`, `CLARITY_PROJECT_ID`) |
| `test/test_seo_meta_*.py`, `test/test_sitemap_seo_exclusion.py`, `test/test_admin_seo.py` | Dedicated test suite |

---

## How to extend the SEO scope

To connect a page not yet in scope to the customizable meta system:

1. Choose a `page_key` that follows the existing convention (see [`page_key` convention](#page_key-convention)); if it introduces a new page category, add the corresponding branch in `page_key_category()` and the relevant entry in `AVAILABLE_VARIABLES` (`app/utils/seo_meta.py`).
2. In the view, import and call `resolve_meta(page_key, current_meta_lang(), default_title, default_description, **context)`, passing in `context` only the values that `_build_variables()` expects for that category (`event=`, `profile=`, `page_title=`).
3. Pass the result to the template as `meta_seo=meta_seo` - `base.html` consumes it automatically for canonical/hreflang/robots/OG/Twitter without further changes.
4. If the page must also be indexed in the sitemap, add its entry in `sitemap_pages_xml()`/`sitemap_events_xml()` **respecting the `excluded_from_sitemap_page_keys()` check** already present in those loops.
5. If the page belongs to a new "list" category (not a single record), consider whether a dedicated editor is needed in `admin/seo_list.html` to list its instances, following the Custom Pages/Events model.

---

## Mistakes to avoid

- **Do not** recompute `title`/`description` ignoring `resolve_meta()` in a view already in scope. The automatic fallback must always be passed as `default_title`/`default_description` to `resolve_meta`, never bypassed with a direct `render_template(title=...)`, otherwise the admin override for that page has no effect.
- **Do not** set `canonical_override` without considering that it disables the automatic hreflang on the same page. It is a deliberate trade-off (the two declarations would be contradictory), not a bug to "fix" by re-enabling both.
- **Do not** add a new page to the sitemaps without the `excluded_from_sitemap_page_keys()` check. Setting `noindex`/`canonical_override` from the admin editor on a page that bypasses it would still make it appear in the sitemap, contradicting its own `<head>`.
- **Do not** interpret an unreplaced placeholder in the admin editor as an engine bug. If it does not apply to the page's category it stays literal on purpose (see [Available variables](#available-variables)): it is a visible signal for staff, not a silent error.
- **Do not** duplicate the cookie consent logic for a new analytics tool. Follow the two-independent-checks pattern (`AppSetting` + `WOConsent.has('measurement')`) described in `README-COOKIES_EN.md`, never just one of the two.
- **Do not** validate a `page_key` coming from the admin URL with an unprotected direct query. Use/extend `_page_key_exists()` (whitelist): a malformed `page_key` must result in `404`, not a server error.
