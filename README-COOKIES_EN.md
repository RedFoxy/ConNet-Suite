# Cookie Consent - Technical Documentation

*[Leggi in italiano](README-COOKIES.md)*

## Table of contents

1. [What it is and why](#what-it-is-and-why)
2. [Categories and consent schema](#categories-and-consent-schema)
3. [UI: banner and preferences panel](#ui-banner-and-preferences-panel)
4. [How individual tools read consent](#how-individual-tools-read-consent)
5. [Public /cookie-policy page](#public-cookie-policy-page)
6. [How to add a new tool or category](#how-to-add-a-new-tool-or-category)
7. [Files involved](#files-involved)
8. [Mistakes to avoid](#mistakes-to-avoid)

---

## What it is and why

The portal uses technical cookies (always active) plus a few optional third-party tools (map, analytics): under GDPR/ePrivacy obligations, those cannot start without explicit user consent. Consent is **granular per category**: the user can allow "Experience" without touching "Measurement", and vice versa.

The mechanism runs client-side: it decides whether to inject a tool's `<script>` by checking a preference saved in `localStorage`. It does not delete cookies or block anything at network level. Each tool has to read that preference and respect it: a new one added without the matching check (see [section 6](#how-to-add-a-new-tool-or-category)) starts without consent and breaks the "opt-in before tracking" principle.

---

## Categories and consent schema

The categories follow a model widespread in the industry (necessary/functionality/experience/measurement/marketing), with wording tailored to the project:

| Category | Always shown? | What it covers today | Toggle disableable |
|---|---|---|---|
| **Necessary** | Yes | Session, CSRF, 2FA "remember device", Stripe anti-fraud cookie, Cloudflare Turnstile on public forms (anti-spam, no profiling cookies, since v1.127.1), Google reCAPTCHA v2 when active (`_GRECAPTCHA`, Google LLC technical security cookie, row shown only while reCAPTCHA is active, since v1.127.2) | No - always active, switch disabled in the UI |
| **Functionality** | Only if in use | No tool currently uses it | - |
| **Experience** | Yes | Google Maps on the event detail page and on location pages; YouTube/Vimeo videos embedded in editorial content (e.g. homepage blocks) | Yes |
| **Measurement** | Only if `GA4_MEASUREMENT_ID` or `CLARITY_PROJECT_ID` is configured | Google Analytics 4, Microsoft Clarity | Yes |
| **Marketing** | Only if in use | No tool currently uses it | - |

A category appears in the preferences panel and in the cookie policy **only if it has at least one tool actually configured**, by design: no toggle is shown if it controls nothing.

**Storage**: `localStorage`, key `connet_cookie_consent_v3`, JSON value:

```json
{ "necessary": true, "functionality": false, "experience": false, "measurement": false, "marketing": false }
```

`necessary` is always `true` and requires no choice. Previous versions of the key (`connet_cookie_consent_v2` and older, a binary `"all"`/`"essential"` flag) are ignored: the key gets a new version on purpose whenever the consent mechanism changes substantially, so every user reviews the choice with the new UI. The old value must not be converted silently.

### Shared helper `window.WOConsent`

Defined at the top of the `<head>` of `base.html`, before any script conditioned on consent:

```js
window.WOConsent.get()               // current object or null if the user hasn't chosen yet
window.WOConsent.has('measurement')  // true/false for a single category
window.WOConsent.save({...})         // writes the entire object (necessary forced to true)
window.WOConsent.grant(['experience']) // authorizes ONLY the indicated categories, without touching the others
```

`grant()` is meant for cases where the user accepts a single category from a specific point in the UI (e.g. the "Load map" button under a map not yet loaded) and must **never** also set the other categories. The first version of the mechanism had exactly this bug: the "load map only" button saved "everything accepted", so it accepted analytics too.

---

## UI: banner and preferences panel

The markup of both is in `app/templates/base.html`, the JS in `app/static/js/base/cookie-banner.js`:

- **Banner** (`#gdpr-cookie-banner`): fixed bottom bar, shown if `WOConsent.get()` is `null` (no saved choice). Three buttons: **Customize** (opens the panel), **Reject all**, **Accept all**.
- **Preferences panel** (`#cookieDetailsModal`, Bootstrap modal): one card per active category, with a switch (`form-check form-switch`) and description. At the bottom: **Reject all** / **Accept all** / **Save preferences** (the latter reads the current state of the switches). Link to the [full cookie policy](#public-cookie-policy-page).
- **Reopening**: the "Manage cookies" link in the footer does not clear the saved choice: it reopens the panel (`bootstrap.Modal.getOrCreateInstance(...).show()`, **never** `new bootstrap.Modal()`) pre-filled with the current values, via the `show.bs.modal` event which calls `syncSwitchesFromStorage()`.
- All buttons that save a choice call `location.reload()` right away: the scripts conditioned in `<head>` start (or stay off) with the updated state, with no client-side injection and removal of each tool.

---

## How individual tools read consent

| Tool | File | Category | How it is gated |
|---|---|---|---|
| Google Analytics 4 | `app/templates/base.html` (head) | `measurement` | `if (!window.WOConsent.has('measurement')) return;` before injecting `gtag.js` |
| Microsoft Clarity | `app/templates/base.html` (head) | `measurement` | Same gate as GA4, before the official Clarity tag |
| Google Maps (event and location map) | `app/templates/partials/_map_consent_script.html` (included by `events/_event_header.html` and `locations/location_page.html`) | `experience` | On page load: `if (window.WOConsent.has('experience')) loadAllMaps();`. The per-single-map "Load map" button calls `WOConsent.grant(['experience'])`, never a broader consent |
| YouTube/Vimeo video (CMS content, e.g. homepage blocks) | `app/static/js/base/embed-consent.js` (loaded by `base.html` at the end of `<body>`) | `experience` | The iframe is stored in the DB **without** a direct `src` (see below): on `DOMContentLoaded`, every `iframe[data-consent-src]` is hydrated immediately if `WOConsent.has('experience')`, otherwise replaced with a "Load content" placeholder button that calls `WOConsent.grant(['experience'])` only on click |

GA4 and Clarity **also** depend on an `AppSetting` (`GA4_MEASUREMENT_ID`, `CLARITY_PROJECT_ID`, in Admin → Settings → Analytics tab): if the ID is not configured the script is not even emitted in the markup, whatever the consent. The two checks are independent and both are required.

**Domains allowed by the CSP** (`app/__init__.py:_CSP_POLICY`): GA4/GTM `www.googletagmanager.com`, `*.googletagmanager.com`, `*.google-analytics.com`, `*.analytics.google.com`, `*.g.doubleclick.net`, `www.google.com`; Tag Assistant `tagassistant.google.com` (script, connect, frame); Clarity `www.clarity.ms`, `*.clarity.ms` (actual script on `scripts.clarity.ms`, collection on `*.clarity.ms`), pixels `c.clarity.ms`/`c.bing.com`. A missing domain blocks the tool only in the browser ("Refused to load… Content Security Policy" in the console), with no server error.

### YouTube/Vimeo videos in CMS content

Free editorial blocks (TinyMCE) can contain a video `<iframe>`. Unlike GA4, Clarity and the map, this content is free HTML written by staff rather than a fixed script in the code, so the gate applies at **save time** as well as on read. Today it is supported on: the homepage columns (`HomeContentColumnTranslation.body`), the event description (`EventTranslation.description`), the event ticket/gadget/option description (`EventTicketTranslation`/`GadgetTranslation`/`EventOptionTranslation.description`), the Dealer's Den/Panel/Volunteer FAQs (`PageFAQ.answer`/`PageFAQTranslation.answer`) and the volunteer department description (`VolunteerDepartmentTranslation.description`). They all use the same `extended_valid_elements` (presets `page_embed`, `compact`, `kit` and `department` in `static/js/wo-tinymce.js`, v1.136.0) and the same sanitizer on save (the FAQs and the department description share a single code path: `sanitize_faq_answer()`, an alias of `sanitize_content_with_embeds()`). To enable it on a further field, follow the same pattern (see section 6 below).

**Note**: `PageWelcomeTranslation.content` (Dealer's Den/Panel/Volunteer welcome banner) and `CustomPageTranslation.content` (free CMS pages) stay on plain `sanitize_welcome()`: no video, only the base allowlist. Before 14/09/2026 these two fields had no sanitization at all.

- **Save** (all fields listed above call `sanitize_content_with_embeds()`, or its alias `sanitize_faq_answer()`, in `app/utils/content.py`): the body goes through bleach with `sanitize_welcome`'s allowlist plus `<iframe>`. An `<iframe src="...">` is only accepted if the host is one of those already allowlisted in the CSP's `frame-src` (`app/__init__.py:_CSP_POLICY`: YouTube, YouTube-nocookie, Vimeo); otherwise the whole iframe is dropped. For an accepted iframe, a YouTube URL is rewritten to the `-nocookie` domain (less tracking even once consent is given) and **moved** from the `src` attribute to `data-consent-src`/`data-consent-category="experience"` (plus, when available, `data-consent-thumb`/`data-consent-open-url` for the clickable preview): a direct `src` to a third-party domain never ends up in the DB.
- **Read**: `index.html` (and any other template) still does `{{ t.body|safe }}` unchanged: the saved HTML has no `src`, so the browser downloads nothing until the generic script `static/js/base/embed-consent.js` (loaded by `base.html`) hydrates the iframe (see table above).
- An iframe saved **before** this protection (with a direct `src` already in the DB) stays dangerous until it is run through `sanitize_content_with_embeds()` by hand: there is no automatic migration of existing content.

---

## Public /cookie-policy page

Route `shop.cookie_policy` (`app/blueprints/shop/pages.py`), template `app/templates/cookie_policy.html`. Content:

- Data controller (read from the `ISSUER_*` `AppSetting`s, the same ones used in the footer and on receipts).
- One section per active category, with a table per individual tool: technical name, provider, duration, purpose.
- The "Measurement" section (and the individual GA4/Clarity rows within it) only appears if the relevant `AppSetting` is configured, as in the preferences panel: a tool that is not running is not documented.
- A button at the top that reopens `#cookieDetailsModal` (same markup/JS as `base.html`, since the page extends `base.html`).

Linked from: preferences panel (`base.html`), footer (`base.html`), sitemap (`shop.sitemap_pages_xml`) and `llms.txt` (`shop.llms_txt`).

> GA4 and Microsoft Clarity, the only two tools currently in the "Measurement" category, are also documented in [`README-SEO_EN.md`](README-SEO_EN.md#analytics-google-analytics-4--microsoft-clarity) for the `AppSetting`s that enable them. The consent mechanism itself is described only here.

---

## How to add a new tool or category

1. **If the tool belongs to an already-existing category** (e.g. a new measurement tool besides GA4/Clarity):
   - Add the `AppSetting` that enables/disables it (follow the `CLARITY_PROJECT_ID` pattern in `init-setup.py`).
   - In the conditioned `<script>` block in `base.html`, open with `if (!window.WOConsent.has('<category>')) return;` before injecting anything that touches third-party network/cookies.
   - Add the corresponding row to the category's table in `cookie_policy.html`, inside the `{% if ... %}` block that already conditions that category.
2. **If a new category is needed** (e.g. "Marketing" with its first real tool):
   - Add the card in the preferences panel (`base.html`, inside `#cookieDetailsModal`) with an `{% if has_<category>_trackers %}` computed from the relevant `AppSetting`s, following the `has_measurement_trackers` model.
   - Add `'<category>'` to the `ALL_CATEGORIES` array in `static/js/base/cookie-banner.js` (needed by `syncSwitchesFromStorage`/`saveFromSwitches`/`acceptAll`/`rejectAll` to include it).
   - Add the corresponding section in `cookie_policy.html`.
   - `window.WOConsent.DEFAULTS` in `base.html` (head) must include the new key with default `false`.
3. **Never** let a third-party script start just because an `AppSetting` is set: the consent gate is always the first check in the block, before any other condition.
4. **To enable video embeds (YouTube/Vimeo) on a new HTML editorial field** (besides those already listed above):
   - Set up that field's editor with a `static/js/wo-tinymce.js` preset that already has `extended_valid_elements: 'iframe[src|width|height|name|align|frameborder|allow|allowfullscreen|referrerpolicy|title|loading|style]'` and `media_live_embeds: true` (`page_embed`, `compact`, `kit`, `department`), or pass the two keys as overrides to `WOTinymce.init` (examples: `app/templates/admin/home_content/row_edit.html`, `app/templates/admin/event_detail/description.html`).
   - On the server-side save path, replace `sanitize_welcome(...)` with `sanitize_content_with_embeds(...)` (import from `app.utils.content`) for that specific field. **Do not** change `sanitize_welcome` itself: the iframe would then be allowed everywhere, including fields without the client-side JS gate.
   - No need to touch `base.html` or `embed-consent.js`: the hydration script (`iframe[data-consent-src]`) is generic and runs on any page, not just home/events.
   - The field's rendering must already go through Jinja's `|safe` (needed for any free HTML, not video-specific).

---

## Files involved

| File | Role |
|---|---|
| `app/templates/base.html` | `WOConsent` helper, banner, preferences panel, GA4/Clarity scripts (inline) |
| `app/static/js/base/cookie-banner.js`, `embed-consent.js` | Consent-management JS (banner/preferences) and video embed gate |
| `app/templates/partials/_map_consent_script.html` | Google Maps injection conditioned on the `experience` category (event header, location page) |
| `app/templates/cookie_policy.html` | Public detail page per category/tool |
| `app/blueprints/shop/pages.py`, `app/blueprints/shop/seo.py` | `/cookie-policy` route, entry in `sitemap.xml` and in `llms.txt` |
| `app/blueprints/admin/settings.py`, `init-setup.py` | `AppSetting`s that enable individual tools (`GA4_MEASUREMENT_ID`, `CLARITY_PROJECT_ID`) - Analytics tab |
| `app/utils/content.py` (`sanitize_content_with_embeds`) | Sanitization + upstream (save-time) gating of video `<iframe>`s in CMS content |
| `app/blueprints/admin/home_content.py` | Uses `sanitize_content_with_embeds` for the homepage column body |
| `app/blueprints/admin/events.py` | Uses `sanitize_content_with_embeds` for event description, ticket, gadget and option |
| `app/blueprints/admin/dealers.py`, `panels.py`, `volunteers.py` | Use `sanitize_faq_answer` (= `sanitize_content_with_embeds`) for FAQs; `volunteers.py` also for the department description |

---

## Mistakes to avoid

- **Do not** automatically convert/migrate an old binary consent (`v2` or earlier) to the new per-category schema: a substantial change to the consent mechanism requires a new explicit user choice, not a silent inference.
- **Do not** use `WOConsent.save({...})` to authorize a category "in passing" when the user has interacted with a specific control (e.g. "load map only"): use `WOConsent.grant([...])`, which touches only the indicated categories.
- **Do not** show a category/row in the panel or in the cookie policy for a tool that is not actually configured: better to hide it dynamically (`{% if ... %}` on the relevant `AppSetting`) than to show a control that does nothing.
- **Do not** condition a third-party script only on the `AppSetting` that enables it, skipping the `WOConsent.has(...)` check: they are two independent gates, both are required.
