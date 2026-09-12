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

The portal uses technical cookies (always active) plus a few optional third-party tools (map, analytics): under GDPR/ePrivacy obligations, those cannot start without explicit user consent. Consent is **granular per category** - the user can authorize "Experience" without touching "Measurement", and vice versa, it is not a single all-or-nothing switch.

It is not a generic cookie-wiper nor a network-level block, but a client-side mechanism: it decides whether to inject a given tool's `<script>` by checking a preference saved in `localStorage`. The tools themselves, reading that preference, are responsible for respecting it - a new one added without the corresponding check (see [section 6](#how-to-add-a-new-tool-or-category)) starts without consent, violating the "opt-in before tracking" principle.

---

## Categories and consent schema

The categories follow a model widespread in the industry (necessary/functionality/experience/measurement/marketing), with wording tailored to the project:

| Category | Always shown? | What it covers today | Toggle disableable |
|---|---|---|---|
| **Necessary** | Yes | Session, CSRF, 2FA "remember device", Stripe anti-fraud cookie | No - always active, switch disabled in the UI |
| **Functionality** | Only if in use | No tool currently uses it | - |
| **Experience** | Yes | Google Maps on the event detail page | Yes |
| **Measurement** | Only if `GA4_MEASUREMENT_ID` or `CLARITY_PROJECT_ID` is configured | Google Analytics 4, Microsoft Clarity | Yes |
| **Marketing** | Only if in use | No tool currently uses it | - |

A category appears in the preferences panel and in the cookie policy **only if it has at least one tool actually configured** - avoiding a toggle that controls nothing is a deliberate choice, not an omission.

**Storage**: `localStorage`, key `connet_cookie_consent_v3`, JSON value:

```json
{ "necessary": true, "functionality": false, "experience": false, "measurement": false, "marketing": false }
```

`necessary` is always `true` and requires no choice. Previous versions of the key (`connet_cookie_consent_v2` and older, a binary `"all"`/`"essential"` flag) are ignored: a version change to the key is intentional every time the consent mechanism changes substantially, and forces all users to review their choice with the new UI - it must not be "migrated" silently by converting the old value.

### Shared helper `window.WOConsent`

Defined at the top of the `<head>` of `base.html`, before any script conditioned on consent:

```js
window.WOConsent.get()               // current object or null if the user hasn't chosen yet
window.WOConsent.has('measurement')  // true/false for a single category
window.WOConsent.save({...})         // writes the entire object (necessary forced to true)
window.WOConsent.grant(['experience']) // authorizes ONLY the indicated categories, without touching the others
```

`grant()` is meant for cases where the user accepts a single category from a specific point in the UI (e.g. the "Load map" button under a map not yet loaded) - it must **never** also set the other categories. A bug fixed in the first version of this mechanism was exactly this: a "load map only" button set global consent to "everything accepted", implicitly also accepting analytics.

---

## UI: banner and preferences panel

Both live in `app/templates/base.html`:

- **Banner** (`#gdpr-cookie-banner`): fixed bottom bar, shown if `WOConsent.get()` is `null` (no saved choice). Three buttons: **Customize** (opens the panel), **Reject all**, **Accept all**.
- **Preferences panel** (`#cookieDetailsModal`, Bootstrap modal): one card per active category, with a switch (`form-check form-switch`) and description. At the bottom: **Reject all** / **Accept all** / **Save preferences** (the latter reads the current state of the switches). Link to the [full cookie policy](#public-cookie-policy-page).
- **Reopening**: the "Manage cookies" link in the footer does not clear the saved choice - it reopens the panel (`bootstrap.Modal.getOrCreateInstance(...).show()`, **never** `new bootstrap.Modal()`) pre-filled with the current values, via the `show.bs.modal` event which calls `syncSwitchesFromStorage()`.
- All buttons that save a choice call `location.reload()` right after: the simplest way to (re)start or block the scripts conditioned in `<head>` with the updated state, without handling dynamic injection/removal of each individual tool client-side.

---

## How individual tools read consent

| Tool | File | Category | How it is gated |
|---|---|---|---|
| Google Analytics 4 | `app/templates/base.html` (head) | `measurement` | `if (!window.WOConsent.has('measurement')) return;` before injecting `gtag.js` |
| Microsoft Clarity | `app/templates/base.html` (head) | `measurement` | Same gate as GA4, before the official Clarity tag |
| Google Maps (event map) | `app/templates/events/_event_header.html` | `experience` | On page load: `if (window.WOConsent.has('experience')) loadAllMaps();`. The per-single-map "Load map" button calls `WOConsent.grant(['experience'])`, never a broader consent |

Both GA4 and Clarity are **also** conditioned on an `AppSetting` (`GA4_MEASUREMENT_ID`, `CLARITY_PROJECT_ID` - see Admin → Settings → Analytics tab): if the ID is not configured the script is not even emitted in the markup, regardless of consent. The two checks are independent and both must be satisfied.

---

## Public /cookie-policy page

Route `shop.cookie_policy` (`app/blueprints/shop.py`), template `app/templates/cookie_policy.html`. Content:

- Data controller (read from the `ISSUER_*` `AppSetting`s, the same ones used in the footer and on receipts).
- One section per active category, with a table per individual tool: technical name, provider, duration, purpose.
- The "Measurement" section (and the individual GA4/Clarity rows within it) only appears if the relevant `AppSetting` is configured - same conditional visibility logic as the preferences panel, so as not to document a tool that is not actually running.
- A button at the top that reopens `#cookieDetailsModal` (same markup/JS as `base.html`, since the page extends `base.html`).

Linked from: preferences panel (`base.html`), footer (`base.html`), sitemap (`shop.sitemap_pages_xml`) and `llms.txt` (`shop.llms_txt`).

> GA4 and Microsoft Clarity - the only two tools currently in the "Measurement" category - are also documented in [`README-SEO_EN.md`](README-SEO_EN.md#analytics-google-analytics-4--microsoft-clarity) from the opposite angle: which `AppSetting`s enable them. This document remains the sole source for the consent mechanism itself.

---

## How to add a new tool or category

1. **If the tool belongs to an already-existing category** (e.g. a new measurement tool besides GA4/Clarity):
   - Add the `AppSetting` that enables/disables it (follow the `CLARITY_PROJECT_ID` pattern in `init-setup.py`).
   - In the conditioned `<script>` block in `base.html`, open with `if (!window.WOConsent.has('<category>')) return;` before injecting anything that touches third-party network/cookies.
   - Add the corresponding row to the category's table in `cookie_policy.html`, inside the `{% if ... %}` block that already conditions that category.
2. **If a new category is needed** (e.g. "Marketing" with its first real tool):
   - Add the card in the preferences panel (`base.html`, inside `#cookieDetailsModal`) with an `{% if has_<category>_trackers %}` computed from the relevant `AppSetting`s, following the `has_measurement_trackers` model.
   - Add `'<category>'` to the `ALL_CATEGORIES` array in the `base.html` script (needed by `syncSwitchesFromStorage`/`saveFromSwitches`/`acceptAll`/`rejectAll` to include it).
   - Add the corresponding section in `cookie_policy.html`.
   - `window.WOConsent.DEFAULTS` in `base.html` (head) must include the new key with default `false`.
3. **Never** let a third-party script start just because an `AppSetting` is set: the consent gate is always the first check in the block, before any other condition.

---

## Files involved

| File | Role |
|---|---|
| `app/templates/base.html` | `WOConsent` helper, banner, preferences panel, GA4/Clarity scripts, consent-management JS |
| `app/templates/events/_event_header.html` | Google Maps injection conditioned on the `experience` category |
| `app/templates/cookie_policy.html` | Public detail page per category/tool |
| `app/blueprints/shop.py` | `/cookie-policy` route, entry in `sitemap.xml` and in `llms.txt` |
| `app/blueprints/admin/settings.py`, `init-setup.py` | `AppSetting`s that enable individual tools (`GA4_MEASUREMENT_ID`, `CLARITY_PROJECT_ID`) - Analytics tab |

---

## Mistakes to avoid

- **Do not** automatically convert/migrate an old binary consent (`v2` or earlier) to the new per-category schema: a substantial change to the consent mechanism requires a new explicit user choice, not a silent inference.
- **Do not** use `WOConsent.save({...})` to authorize a category "in passing" when the user has interacted with a specific control (e.g. "load map only"): use `WOConsent.grant([...])`, which touches only the indicated categories.
- **Do not** show a category/row in the panel or in the cookie policy for a tool that is not actually configured: better to hide it dynamically (`{% if ... %}` on the relevant `AppSetting`) than to show a control that does nothing.
- **Do not** condition a third-party script only on the `AppSetting` that enables it, skipping the `WOConsent.has(...)` check: they are two independent gates, both are required.
