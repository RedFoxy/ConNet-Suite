# Support page

Public page with help videos (YouTube, Vimeo or other links) managed from the admin panel, with a separate list per language. Introduced in v1.108.0.

## Contents

- [Models](#models)
- [Routes](#routes)
- [Visibility](#visibility)
- [Thumbnails and security limits](#thumbnails-and-security-limits)
- [Admin panel](#admin-panel)
- [Permission](#permission)
- [Cookie consent and modal](#cookie-consent-and-modal)
- [Chapters](#chapters)
- [SEO and sitemap](#seo-and-sitemap)
- [Tests](#tests)
- [Migration and deploy](#migration-and-deploy)

## Models

Defined in `app/models/cms.py`.

- `SupportPageSettings`: single row, `is_active` (default `True`). When off, the page is unreachable in every language.
- `SupportPageTranslation`: `lang` (unique) and `title` (page H1). One row per language in `Config.LANGUAGES`; defaults "Supporto" / "Support" (`DEFAULT_TITLES` in the service).
- `SupportVideo`: `lang`, `title` (box H2), `url` (validated with `safe_link_url`), `thumbnail` (relative path, optional), `thumbnail_auto` (thumbnail fetched from the link), `display_order`, `is_active`, `chapters` (pasted chapter text, optional), `created_at`, `updated_at`.

Logic in `app/services/support_page_service.py`: `page_visible(lang)`, `page_title(lang)`, `visible_videos(lang)`, `video_embed(url)`, `parse_chapters(text)`, thumbnail fetching and storage.

## Routes

Public (`app/blueprints/shop/pages.py`, view `support_page`):

| Address | Language | Notes |
|---------|----------|-------|
| `/it/supporto` | it | canonical Italian version |
| `/en/support` | en | canonical English version |
| `/supporto` | it (fixed) | served directly, **no redirect** |
| `/support` | en (fixed) | served directly, **no redirect** |

For a logged-in user the four pages are rendered in the URL language but the session language stays the profile one (v1.109.2, see README_EN.md, "Interface language: profile vs URL").

The unprefixed versions declare the prefixed one as `canonical`. The `canonical` also points to the prefixed URL when the other language has no videos (no `hreflang` to a 404 page).

Language switcher (`set_language`): from `/supporto` it goes to `/en/support`, from `/support` to `/it/supporto` (the unprefixed routes are mapped in `localized_alternates` onto the prefixed pair; `hreflang` stays skipped because they always declare a `canonical`). If the chosen language has no active videos it goes to that language's home (`/it/` or `/en/`) instead of a 404.

Admin (`app/blueprints/admin/support.py`): `/admin/support`, `/admin/support/settings` (POST), `/admin/support/videos/new/<lang>`, `/admin/support/videos/<id>` (edit), `.../toggle`, `.../delete`, `.../thumbnail` (fetch the thumbnail again), `/admin/support/videos/reorder/<lang>`.

## Visibility

The page returns 200 only if `SupportPageSettings.is_active` is true **and** the request language has at least one active video; otherwise 404. The "Supporto"/"Support" link in the gray row above the menu bar (last entry, after "Regolamenti" and "Unisciti a noi"; from 992px), in the mobile menu and in the footer follows the same rule, evaluated on the current language (context processor memoized per request: two queries, page settings and first active video of the language). The context processor is tolerant: if the tables do not exist yet (`ProgrammingError`/`OperationalError`, new web started before the migration) it rolls back, hides the link and logs a warning, with no 500 on public pages; only `/supporto` itself may fail until the migration is applied. Menu visibility uses the language of `page_url`, not only the request language.

"Serve aiuto?" link (since 16/10/2026, v1.110.5), same visibility rule: partial `_support_help_link.html` (styled like "Password dimenticata?") on the username row of login and registration and in the membership record header; on the Rooms page the `.wo-room-help-link` at the top of the content is shown at every width (previously mobile only).

## Thumbnails and security limits

Thumbnail selection order:

1. manually uploaded image (click, drag, Ctrl+V): never replaced automatically;
2. without an image, on save the portal fetches one from the link and stores it locally under `static/uploads/support/` (original format re-encoded plus a `.webp` sibling; the public page uses `<picture>` and serves WebP to browsers that support it):
   - YouTube (`watch?v=`, `youtu.be/`, `shorts/`, `embed/`): `i.ytimg.com/vi/<id>/maxresdefault.jpg` falling back to `hqdefault.jpg`;
   - Vimeo (`vimeo.com/<id>`, `player.vimeo.com/video/<id>`): `thumbnail_url` from the official oEmbed (`https://vimeo.com/api/oembed.json?url=…`), accepted only when served by `vimeocdn.com`;
   - other links: no automatic fetch and no network request (since v1.109.1 generic pages and their `og:image` are no longer downloaded); upload the thumbnail manually, the admin shows the "automatic previews are only available for YouTube and Vimeo" warning.

Changing the link of a video with an automatic thumbnail fetches it again; if the new link has none, the old one is deleted. "Remove preview" deletes the file without downloading again.

Download limits (`support_page_service.py`):

- `https` only, port 443;
- known YouTube/Vimeo hosts only (`_thumb_host_allowed`: `i.ytimg.com`, `img.youtube.com`, `vimeo.com`, `*.vimeocdn.com`), with URLs built by the server;
- host must resolve to public addresses (`_host_is_public`: no loopback, private or link-local networks);
- redirects not followed (treated as "not found");
- 5 s timeout per operation and a 10 s total deadline (`_FETCH_DEADLINE`);
- image up to 5 MiB, image content types only (Vimeo oEmbed: JSON only);
- image up to 25 megapixels (`_MAX_THUMB_PIXELS`) to avoid allocating hundreds of MB when decoding.

If fetching fails the video is still saved, with a warning in the admin and a play-icon placeholder on the page. Deleting the video or replacing the thumbnail removes the previous file.

## Admin panel

`/admin/support`, "Pagina Supporto" entry in the Home menu.

- Top: H1 title for each language and the "page active" switch.
- One tab per language (anchor `#lingua-<lc>`, no query params) with small thumbnail, title, link, status; drag-and-drop reorder (SortableJS), enable/disable, delete with confirmation.
- "View the page (IT/EN)" inside each tab, with the URL of that tab's language (`url_for` of the localized routes `/it/supporto`, `/en/support`; not the staff session language). When the page is not visible in that language (`page_visible` false) the button is disabled with the explanation "No active videos in this language: the public page is not visible." (or the "page off" message when the page is disabled).
- Video form: title, language (select with `Config.LANGUAGES`, validated), link, chapters (optional, with a live preview of the recognized chapters), thumbnail (upload by click/drag/Ctrl+V), "Fetch the preview again" (YouTube/Vimeo links only), "Remove preview".
- Language change: the video moves to the end of the new language's list (`display_order` = max + 1) and the redirect goes to `#lingua-<new>`. On creation the form language also wins.
- Failed validation (create or edit): the form shows the submitted values again (title, link, language, chapters) and the stored video is left unchanged; the chosen image file must be selected again (browser limitation).
- Empty or unsafe link (`javascript:` and similar): rejected with a message.

## Permission

`content.manage_support`, in `init-setup.py:PERMISSIONS`, assigned to `Direttivo` (plus the `admin.all` bypass). All admin routes of the page require it.

## Cookie consent and modal

Grid `row-cols-1 row-cols-md-2 row-cols-lg-3`; each box has an `<h2>` and a clickable thumbnail with a play icon.

- YouTube/Vimeo: modal with an iframe (`youtube-nocookie.com`, `player.vimeo.com`, autoplay) behind the `WOConsent` `experience` category. Without consent: notice, "Accept and watch" button and a direct link ("Open on YouTube" / "Open on Vimeo").
- Other links: new tab (`target="_blank" rel="noopener"`).
- Closing the modal empties the iframe and stops the video. The modal uses `bootstrap.Modal.getOrCreateInstance`. No new cookies.

## Chapters

YouTube and Vimeo videos only (`video_embed` not `None`); for other links the chapter text stays stored but is not shown.

- Admin: "Capitoli" textarea in the video form; paste the lines from the YouTube description (e.g. `00:00 Introduction`). Text stored as is (`strip`, at most 10000 characters, empty = `NULL`). Next to it, a live preview of the recognized chapters (JS replicating the parser; the server remains the source of truth). Rules shared by server and JS (v1.109.1): U+FEFF removed everywhere; lines split like `str.splitlines()` (`\n`, `\r`, `\r\n`, `\v`, `\f`, `\x1c`-`\x1e`, `\x85`, U+2028, U+2029); trim like `str.strip()`; cut at 200 code points (not UTF-16 units).
- Parser `parse_chapters(text)` → list of `{seconds, label, time}`:
  - valid line = time at the start of the line (`m:ss`, `mm:ss`, `h:mm:ss`, ASCII digits only, leading spaces allowed), separator (space, `-`, `–`, `—`, `:` or `|`) and title;
  - seconds < 60, minutes < 60 when hours are present; lines without a leading time, with an invalid time or without a title are ignored;
  - sorted by seconds, the first line wins for the same second; title at most 200 characters;
  - `time` normalized for display (`1:25`, `1:02:10`).
- Public page: below the box thumbnail a compact time + title list, always complete (since 15/10/2026, no "Show all" / "Show less"); each chapter opens the modal and starts the video from that time. In the modal, below the video, the full list with the chosen chapter highlighted; with chapters the modal narrows (`has-chapters` class) so video and list fit on screen.
- Jump: the iframe is recreated with the embed URL plus the start time, YouTube `&start=<s>`, Vimeo `#t=<s>s` (no IFrame API).
- Cookie banner: while the video modal is open the `body` gets the `wo-support-video-open` class, which hides `#gdpr-cookie-banner` (otherwise it would cover the bottom of the modal and the chapter list); on close the class is removed and the banner shows again if the visitor has not chosen yet.
- Consent: without consent, clicking a chapter shows the "Accept and watch" box, which then starts the video from the chosen chapter.
- Data for JS: `data-chapters` attribute (JSON via `|tojson`, single-quoted attribute) on the video button; titles always inserted as text (`textContent`).

## SEO and sitemap

SEO key `support_page`, manageable from the SEO module (see `README-SEO_EN.md`). The sitemap includes the page only for languages with active videos and the page enabled (hreflang pair if both, otherwise only the available language).

## Tests

`connet-suite/test/test_support_page.py`: models and seed, the four addresses (200 without redirect, only the language's videos, canonical), 404 and hidden menu, thumbnails (YouTube with fallback, Vimeo via oEmbed, generic links with no network request, hosts outside the allowlist, network errors, limits), per-tab "View the page", submitted values kept on edit, language change, chapter edge cases, rejected `javascript:`, reorder, toggle, permission on admin routes, modal markup, sitemap, language switcher from unprefixed routes and towards languages without videos, menu with missing tables, WebP `<picture>`, reorder with non-ASCII digits, malformed YouTube/Vimeo ids, chapters (parser, admin save, full box list without toggle, JSON data, escaped titles, no chapters for non YouTube/Vimeo links).

```bash
docker exec connet_web pytest -q test/test_support_page.py
```

## Migration and deploy

- Alembic migration `d5f2a8c3b917` (`migrations/versions/d5f2a8c3b917_pagina_supporto.py`): three new tables, no existing data touched.
- Alembic migration `e7b3c9d1f428` (`migrations/versions/e7b3c9d1f428_capitoli_video_supporto.py`): `support_videos.chapters` column (`TEXT`, nullable).
- Deploy order: standard deploy (pull, build, `python upgrade-db.py` to create the tables, restart **web and worker**), then in production:

```bash
docker exec connet_web python init-setup.py
```

to create the `content.manage_support` permission and the initial titles (idempotent, never overwrites existing rows). If `_()` strings change, recompile the `.mo` files.
