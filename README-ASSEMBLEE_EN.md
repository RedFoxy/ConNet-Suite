# Members' assemblies

Management of the members' assemblies required by the Bylaws (Art. 7): convocation, agenda, check-in of attendees, voting delegations, electronic per-item voting, minutes and PDF export.

## Contents

- [Bylaws rules implemented](#bylaws-rules-implemented)
- [Data model](#data-model)
- [Full flow](#full-flow)
- [Permissions](#permissions)
- [Check-in: available modes](#check-in-available-modes)
- [Voting delegations](#voting-delegations)
- [Voting on agenda items](#voting-on-agenda-items)
- [Minutes](#minutes)
- [Convocation via certified email (PEC)](#convocation-via-certified-email-pec)
- [Known limitations](#known-limitations)

## Bylaws rules implemented

All statutory logic lives in `app/services/assembly_service.py`. No route computes quorum, electorate or outcomes on its own: they always go through it.

### Assembly type

Each `Assembly` has a single `assembly_type`, valid for the whole session (no mixed quorum between items of the same session):

- `ordinaria` (ordinary)
- `modifica_statuto` (bylaws amendment)
- `straordinaria_scioglimento` (dissolution/merger/transformation)

### Electorate

A member is eligible to vote for an assembly if, as of the first call date:

- their most recent `UserProfile` (`is_latest=True`) is approved (`UserProfile.approved_clause()`: this also holds with a pending data change after admission);
- they have been a member **continuously** for at least 90 days before `first_call_at` (`continuous_membership_since(user) <= cutoff`, see below);
- a fee (`membership_periods` period) covers that date (v1.101.0, see README-MEMBERSHIP-PERIODS_EN.md); for profiles without periods `calculate_membership_expiry(membership_paid) >= first_call_at` still applies.

`membership_paid` (date of the LAST fee payment) alone is not enough to calculate seniority, because it is overwritten on every renewal: a member who renews on time every year would always show a "recent" `membership_paid` despite years of continuous membership. `continuous_membership_since(user)` (`app/services/assembly_service.py`) instead reconstructs the historical sequence of fee payments from paid `Order`s (`item_type='membership'`, same filter as `membership_service.recalculate_user_membership`, the only source with the real payment history) and determines since when membership has been uninterrupted. Two events reset seniority and restart the 3-month count from the following payment or readmission:

- **automatic forfeiture** (Art. 5 of the Statute): more than 30 days between a payment's calculated expiry and the next payment. This is an approximation: the Statute ties forfeiture to "30 days from the deadline set by the board and communicated by email", an individual date the system does not track, so `SettingsService.calculate_membership_expiry()` + 30 days is used instead;
- **expulsion or resignation** (Art. 5) followed by readmission: payments made before the member's most recent `UserProfile` version with `status` in `expelled`/`resigned` no longer count, because readmission is a new admission application (Art. 3), even if the payments were close together in time.

Since v1.101.0 the source is the `membership_periods` table: seniority starts from the fee **payment day**, or from its start if it is for a future period (next year's fee paid in advance), and an exit cuts on the period creation date. `Order`s remain the source only for users without periods.

If no membership `Order` exists for the user (e.g. `membership_paid` set manually by staff, historical pre-system cases), the current profile's `membership_paid` is used as a fallback.

`admin_decision_at` (date of the board's admission resolution) is not used: admission to the association is completed by the fee payment, not by the administrative decision alone. Changed on 2026-09-20 after finding that `admin_decision_at` was historically `NULL` for the large majority (~86%) of already-approved members, while `membership_paid` and the order history are populated for nearly all of them.

### Freezing the electorate

When the session is opened (`open_assembly`, transition `convocata` → `in_corso`), the electorate computed at that moment is frozen into `AssemblyAttendee` rows (one per eligible member) and the total count into `Assembly.eligible_voters_snapshot_count`. From then on:

- later admissions/expulsions no longer change who is eligible to vote for this session;
- every quorum/absolute-majority threshold always uses `eligible_voters_snapshot_count`, never a fresh query on the live electorate.

`open_assembly` is not idempotent: calling it again on an assembly already `in_corso` raises an `IntegrityError` on the `(assembly_id, user_id)` unique constraint of `AssemblyAttendee`. Routes always check `status == 'convocata'` before calling it.

Each `AssemblyAttendee` also freezes `is_administrator` (whether the user held the `Direttivo`/Board role at opening time), used to exclude board members from voting on items concerning their own liability.

Likewise, `open_assembly` freezes into `Assembly.opened_in_first_call` whether the session was constituted before or after the second-call time (`datetime.utcnow() < second_call_at`, evaluated once, at opening). No other code path should recompute this comparison live. Without the freeze, a session opened on first call with insufficient quorum would see the required threshold drop on its own (for `ordinaria` the second-call quorum is 0) as soon as the second-call time from the agenda is reached, with no formal reconvening act. `admin.assembly_agenda_open_vote` and `admin.assembly_quorum_status` are the only two consumers, and they always read `assembly.opened_in_first_call`.

### Constitutive quorum (`required_quorum`)

| Assembly type | First call | Second call |
|---|---|---|
| `ordinaria` | 50% of eligible members (rounded up) | no quorum (0) |
| `modifica_statuto` | 75% of eligible members | 30% of eligible members |
| `straordinaria_scioglimento` | no separate constitutive threshold (`None`) | no separate constitutive threshold (`None`) |

For `straordinaria_scioglimento` the 75% constraint applies directly to the vote outcome (see below), not to the session's constitution.

Effective attendance count (`effective_presence_count`) sums:

- `AssemblyAttendee` rows with `presence` other than `assente` (in person or remote);
- `AssemblyDelegation` rows with an active delegation (`revoked_at IS NULL`) for this assembly.

The constitutive quorum is **informational only**: if it is not reached, nothing blocks `open_voting`/`record_vote`/`close_voting`, and the decision on the session's validity stays with staff/the chair. To help with that decision, `admin.assembly_agenda_open_vote` shows a non-blocking `warning` flash when staff open voting on an item while the constitutive quorum has not yet been reached (in addition to the existing live quorum dashboard).

To avoid double-counting the same member (present AND delegating), `submit_delegation` rejects with a `ValueError` a delegation submitted by a member who is already an `AssemblyAttendee` with `presence != 'assente'` for that assembly (the check is only possible once the session is open, when this row exists).

`open_voting(agenda_item)` is exclusive: it rejects with a `ValueError` opening an item if ANOTHER item of the same assembly is already `vote_status == 'in_votazione'`. The chair cannot accidentally open two agenda items to a vote at once: the first must be closed with `close_voting` before the next one is opened. `admin.assembly_agenda_open_vote` shows the error as a `danger` flash.

### Outcome of the vote per item (`agenda_item_outcome`)

- `ordinaria` / `modifica_statuto`: majority of favorable votes among those who voted (favorable > against; abstentions and non-voters excluded from the denominator).
- `straordinaria_scioglimento`: favorable votes must be >= 75% of **all** frozen eligible members (`eligible_voters_snapshot_count`), not only of voters. This is an absolute bylaws threshold, independent of turnout.

The outcome is computed without changing state (`agenda_item_outcome`, also used for preview) and frozen onto `AssemblyAgendaItem.outcome` only when the item is closed (`close_voting`); it is never recomputed afterwards.

### Administrator exclusion

An `AssemblyAgendaItem` with `excludes_administrators=True` (typically "budget approval" or items about the Board's liability) excludes from the vote anyone with `is_administrator=True` in the attendee snapshot, **both the voter and each delegator they represent**. `record_vote` filters out administrator representees row by row (a single query against `AssemblyAttendee` for all representees) instead of rejecting the whole call. An administrator therefore cannot vote by proxy through a non-administrator delegate, and a non-administrator member does not lose their own vote just because they delegated an administrator. The explicit `ValueError` is raised only if no eligible representee remains after filtering (e.g. the administrator votes with no non-administrator delegators).

### Voting delegations: bylaws rules

Statutory limit: a delegate can receive **at most 3 active delegations** for the same assembly. Only `submit_delegation` enforces this limit: `required_quorum`/`effective_presence_count`/`record_vote` sum all non-revoked delegations with no checks of their own.

Additional rules:

- both delegator and delegate must be eligible for that assembly. Before the session opens (`status == 'convocata'`, when no `AssemblyAttendee` row exists yet) eligibility is checked against the live electorate (`eligible_voters`); after opening, against the frozen electorate (`AssemblyAttendee`). A delegation is meant to be submitted in the days between convocation and the session, not only on the day itself;
- self-delegation is not allowed;
- a delegator can have only one active delegation at a time for the same assembly (`UniqueConstraint(assembly_id, delegator_user_id)` on the table, valid across all rows including revoked ones: a revoked delegation row is reused/updated, never re-inserted);
- checking in a delegator (in person, remote or self) automatically revokes their active delegation, since you cannot be present and represented at the same time. Check-in only exists once the session is open, so it affects delegations submitted before opening only after that point;
- **voting in person also revokes a given delegation**: `record_vote` automatically promotes the voter's `AssemblyAttendee` row to `presente_remoto` when they vote for themselves too (see below), and at the same time revokes any ACTIVE delegation they gave to a third party. Without this revocation a delegator could delegate while still `assente`, then vote in person while still counted as an active delegation, which is the double-counting the next point is meant to prevent;
- symmetrically, a member already registered as present (`AssemblyAttendee.presence != 'assente'`) cannot submit a new delegation: raises `ValueError` (once the session is open; before opening this row does not exist yet, so the check does not apply);
- `submit_delegation` rejects the submission if the assembly is not in an active status (`status` not in `'convocata'`/`'in_corso'`). This is a minimal guard, since no code path currently sets the third terminal value documented on the model (`'chiusa'`).

### Voting and delegations

The vote is **single**: whoever votes (delegate or not) casts the same choice for themselves and for each delegator they represent. `record_vote` writes one `AssemblyVote` row for the voter and one for each delegator with an active delegation (same `voter_user_id`/`choice`, different `represented_user_id`). Quorum/outcome counting is a simple group-by on `represented_user_id`, without expanding delegations at runtime.

Differentiated voting per single delegation is not supported (a delegate cannot vote differently for themselves and for a specific delegator): see [Known limitations](#known-limitations).

If the voter has already voted on that item (for themselves or a delegator), the vote is overwritten: there is no immutability constraint before the item is closed.

## Data model

| Table | Purpose |
|---|---|
| `assemblies` | An assembly: type, status (`convocata`/`in_corso`/`chiusa`), location, first/second call dates, check-in mode, convocation text, electorate snapshot |
| `assembly_agenda_items` | Agenda items: title, description, `excludes_administrators` flag, vote status (`non_aperto`/`in_votazione`/`chiuso`), frozen outcome |
| `assembly_attendees` | An eligible member frozen at opening: presence (`assente`/`presente_fisico`/`presente_remoto`), who checked them in, administrator flag |
| `assembly_delegations` | A voting delegation: delegator, delegate, who submitted it (staff or online), revocation date |
| `assembly_votes` | A vote per (item, represented eligible member): actual voter, represented member, choice |
| `assembly_convocation_logs` | Convocation-via-PEC send log: recipient, outcome, error detail |
| `assembly_minutes` | Minutes: discussion notes, generation date, finalization date (after which no longer editable) |

See `app/models/assembly.py` for full constraints (unique constraints, indexes, cascades).

## Full flow

1. **Creation** (`admin.assembly_create`, `assembly.manage` permission): type, location, first/second call dates, check-in mode (`qr` or `self`). Initial status `convocata`.
2. **Agenda** (`admin.assembly_agenda_item_save`): add items, optionally flagged `excludes_administrators`.
3. **Convocation text** (`admin.assembly_convocation_edit`): editable only while `status == 'convocata'`. It can be generated automatically as a starting point (`admin.assembly_convocation_generate`, see below) and then refined by hand in the same textarea.
4. **Sending the convocation** (`admin.assembly_send_convocation`): enqueued on the RQ `high` queue (`send_convocation_job`), sent via certified email (PEC) to the recipients chosen by staff (see [Choosing the convocation recipients](#choosing-the-convocation-recipients)), with a per-recipient log. Blocked after the session has been opened.
5. **Opening the session** (`admin.assembly_open`): freezes the electorate into `AssemblyAttendee`, transitions to `in_corso`. From here on the convocation (text/sending) can no longer be edited.
6. **Check-in**: manual by staff, via QR scanner, or self-service (depending on `checkin_mode`), see below.
7. **Delegations**: submitted online by the member (portal) or recorded by staff, always before or during the session.
8. **Voting per item**: opening (`admin.assembly_agenda_open_vote`) → voting by present/delegated members (`portal_assembly.cast_vote`) → closing with outcome computation (`admin.assembly_agenda_close_vote`).
9. **Live quorum dashboard** (`admin.assembly_quorum_status`, JSON): current attendance+delegations, required quorum and whether it is reached, polled by the admin detail page. Until the session is opened (`status == 'convocata'`, `opened_in_first_call` still `None`), the endpoint returns `{'not_yet_opened': true, 'quorum_reached': null, ...}` instead of computing a fictitious quorum. Before the fix, `is_first_call=None` was read as falsy and for `assembly_type='ordinaria'` produced a required threshold of 0, showing a false "quorum reached" with zero attendees. In this case the template shows a "Session not yet open" message in place of the quorum box.
10. **Minutes**: writing discussion notes (`admin.assembly_minutes_edit`), irreversible finalization (`admin.assembly_minutes_finalize`), PDF export with attendance/delegations/outcomes (`admin.assembly_minutes_pdf`, WeasyPrint).

## Permissions

All admin routes require the `assembly.manage` permission (in addition to the `is_admin_or_staff()` constraint enforced at the `admin_bp` blueprint level). It is assigned by default to the `Direttivo` (Board) and `Segreteria` (Secretariat) roles in `init-setup.py`.

Member-facing routes (`portal_assembly`) require `@login_required` **and**, explicitly in every route, that the current user is an `AssemblyAttendee` for that specific assembly (`_require_attendee`, 403 if not). Login alone is never enough, to avoid IDOR on other members' assemblies/items.

## Check-in: available modes

`Assembly.checkin_mode` sets which self-service check-in is available to a member; staff can **always** check members in manually, whatever the mode:

- **`qr`**: the `POST /admin/assembly/<id>/checkin/qr` route. It accepts the member's `card_token` (16 characters, a column on `UserProfile`, the same identifier printed on the member's physical badge/QR) and translates it into a `presente_fisico` check-in for the given assembly. In the UI: the staff detail page (`app/templates/admin/assembly/detail.html`), once the session is open (`status == 'in_corso'`), has a "Scanner QR" button that opens a modal with the same vendored `html5-qrcode` component already used for event check-in (`app/static/vendor/html5-qrcode/`). On a successful scan the decoded text is sent as `card_token` via a `fetch` POST (with `X-CSRFToken` read from the global meta tag) to the route, which replies in JSON.
- **`self`**: the member records their own attendance from the portal (`POST /assembly/<id>/checkin`, `presente_remoto` presence). With `checkin_mode != 'self'` the route rejects with 403.
- **Manual staff check-in** (`admin.assembly_checkin_manual`): always available regardless of `checkin_mode`; staff explicitly choose `presente_fisico`/`presente_remoto`. In the UI: the same detail page section lists every eligible member (`AssemblyAttendee`) with their current presence. Anyone still `assente` gets a form with two radio buttons (In person/Remote, In person default) and a "Mark present" button that calls the route for that row's user. Members already present have no form: the UI does not correct recorded attendance after the fact, which is only possible via a direct call if ever needed.

With the default `qr` mode (no remote self-checkin for the member), `record_vote` handles the **usual** case of a member attending remotely without going through manual/QR check-in. When the member votes for themselves (not merely as a delegate voting only for others' delegations) and their `AssemblyAttendee` row is still `assente`, the row is automatically promoted to `presente_remoto` before the vote is recorded: voting proves attendance. Delegators being represented are never promoted; only the presence of the voter who actually interacts with the system changes. At the same time, any ACTIVE delegation the voter gave to a third party is revoked (same pattern as check-in, see [Voting delegations: bylaws rules](#voting-delegations-bylaws-rules)); without this revocation the voter would be counted both as present and as an active delegator in the constitutive quorum.

## Voting delegations

See [Bylaws rules implemented](#bylaws-rules-implemented). A delegation can be submitted:

- online by the delegator themselves, from the portal (`portal_assembly.submit_delegation_route`). It is **also accessible before the session opens** (`status == 'convocata'`), in the window between convocation and the assembly where the bylaws expect the delegation to be given; once the session is open the behaviour is the same but checked against the frozen electorate (`AssemblyAttendee`) instead of the live one. The form asks for the **membership number** (`UserProfile.id_member`, 8 digits, printed on the member's physical badge), not `User.id` (never shown to members anywhere on the site). The route resolves it via `UserProfile.query.filter_by(id_member=..., is_latest=True).first()` and, if not found, shows the error "Numero tessera non trovato." with no unhandled exception. There is no new IDOR risk: `id_member` is public by design (see `README-GDPR.md`/CLAUDE.md), so resolving it from a public form is as safe as `User.id` was;
- by staff on behalf of a member (`admin.assembly_delegation_manual`, `POST /admin/assembly/<id>/delegation/manual`, form on the staff detail page), **always available** regardless of session status, for paper delegations presented in person or by email. It sets `submitted_by_staff_id` to whoever registers it. The same statutory checks from `submit_delegation` (eligibility, max 3 delegations per delegate, no self-delegation, no delegation once already present) apply no matter who submits it.

The staff detail page also lists the assembly's active delegations (delegator → delegate) and flags with a badge the ones entered by staff.

## Voting on agenda items

Members vote from the portal with lightweight polling (`GET /assembly/<id>/agenda/<item_id>/status`) that detects an item opening and closing without SSE/WebSocket (a known infrastructure limitation of Gunicorn `gthread`, already documented in `README-NOTIFICATIONS_EN.md`). The vote (`POST /assembly/<id>/agenda/<item_id>/vote`) always uses `current_user` as the voter: the form cannot specify an arbitrary `represented_user_id`, because `record_vote` derives represented members from the voter's active delegations server-side.

## Minutes

- Discussion notes are sanitized like any other editorial HTML content in the project (`sanitize_content_with_embeds`).
- Once finalized (`finalized_at` set), the minutes can no longer be edited and the edit route rejects the request. The `AssemblyMinutes` row is only created on the first save (POST): a plain GET page load never writes to the DB.
- The PDF export (WeasyPrint) includes assembly type, convocation dates, agenda with outcomes, attendance list (who, how), active delegations (delegator → delegate, annotated "(inserita da staff)" when `submitted_by_staff_id` is set, like the badge in the live admin view) and the notes.
- **Attendance/delegation snapshot on finalization**: `admin.assembly_minutes_finalize` freezes the current attendance (`AssemblyAttendee` with `presence != 'assente'`) and active delegations (`AssemblyDelegation` with `revoked_at IS NULL`) into `AssemblyMinutes.attendees_snapshot`/`delegations_snapshot` (JSON, same pattern as `Receipt.issuer_data`), including `submitted_by_staff_id` for each delegation. After finalization `admin.assembly_minutes_pdf` **always** uses this snapshot, never a fresh query. A delegation revoked after finalization (e.g. the delegator arrives late and checks in in person) still appears in the PDF, because it already produced votes counted in the frozen outcome. For minutes still in draft (`finalized_at` unset), the PDF stays live as a preview.

## Convocation text: automatic generation

`generate_convocation_text(assembly)` (`app/services/assembly_service.py`) generates a formal Italian text (plain text, not HTML) from the assembly's data:

- Assembly type mapped to a readable label (`ASSEMBLY_TYPE_LABELS`: `ordinaria` → "Assemblea Ordinaria dei Soci", `modifica_statuto` → "Assemblea Straordinaria per Modifica dello Statuto", `straordinaria_scioglimento` → "Assemblea Straordinaria per Scioglimento").
- Location, first and second call date/time (formatted `%d/%m/%Y alle %H:%M`).
- Numbered agenda, from `assembly.agenda_items` titles ordered by `display_order`.
- The statement admitting electronic voting required by the bylaws (Art. 7), with voter identity verified through authentication on the members' portal.

The route `POST /admin/assembly/<id>/convocation/generate` (`assembly.manage`, same `status == 'convocata'` guard as `assembly_convocation_edit`) sets `Assembly.convocation_text` to the result and commits. The generated text **stays editable by hand** in the same textarea: it is a starting point, since staff may want to refine the location, dates and details of that session.

Before sending (`admin.assembly_send_convocation`), a **non-blocking** check verifies that the current text contains "voto elettronico" (case-insensitive substring match); if it doesn't, a "warning" flash is shown but the send goes ahead. Staff may have phrased the statement differently and remain responsible for the final text's statutory compliance.

## Convocation via certified email (PEC)

Sending uses a **separate** SMTP account from Flask-Mail (dedicated credentials `PEC_SMTP_HOST`/`PEC_SMTP_PORT`/`PEC_USERNAME`/`PEC_PASSWORD`/`PEC_FROM_ADDRESS` in `AppSetting`, sent directly via `smtplib`): the PEC mailbox is a separate service and must not be mixed with the shared configuration of ordinary transactional mail.

Sending is enqueued on the RQ `high` queue (`send_convocation_job(assembly_id, recipient_ids)`) and produces an `AssemblyConvocationLog` for each chosen recipient (outcome `inviata`/`errore`/`non_raggiungibile`, error detail). The recipient is the user's registered email address (`User.email`), not a dedicated per-member PEC field.

The log can be browsed from the staff detail page (`admin/assembly/detail.html`, "Convocation send log" section): recipient, PEC address, outcome, error detail and send date, newest first.

### Choosing the convocation recipients

Staff choose who receives the convocation EMAIL at send time, using **the same recipient-selection mechanism** as `/admin/communications/notify` (and the Email/Telegram broadcast pages): `_apply_target_filter` (`app/blueprints/admin/communications.py`), same set of `target_type` values (`single`, `all`, `p_role`, `staff`, `verified`, `approved`, `membership_valid`, `membership_expired`, `event_upcoming`, `event_past`). The selector UI is a reusable Jinja component (`app/templates/admin/_target_audience_selector.html`, `{% include %}` with select, sub-forms and the user-search/event-population JS), included both in `admin/communications_notify.html` and in the Convocation section of `admin/assembly/detail.html`: same markup, same JS behaviour, one place to maintain. The default preselected for the convocation is `membership_valid` ("All members with a VALID membership fee"), applied even if staff submit the form without selecting anything (backward-compat).

The "Events and Tickets" filter (`event_upcoming`/`event_past`) stays in the select for consistency with the reused component, but the assembly convocation page does not populate the event lists (of little use for a members' communication). Selecting it shows an empty event select and the submit is blocked by `_apply_target_filter`'s standard error message ("Seleziona un evento.").

**Dedicated permission for mass sending** (fixed in review, v1.21.1): sending to a `target_type` other than `single` requires the `assembly.send_broadcast` permission (assigned only to Direttivo in `init-setup.py`), in addition to the base `assembly.manage` used to manage the assembly. This is the same pattern as Email/Telegram/Notifications (`mail.send_global`/`telegram.send_global_msg`/`notifications.send_global`). Without this permission, Segreteria (which has `assembly.manage` but not the broadcast permission) can only convoke one member at a time: the UI hides the mass-send options (same `is_global_allowed` pattern as `communications_notify.html`), and the route rejects them server-side anyway.

**Separation from voting rights**: convocation recipient selection (`_apply_target_filter`, above) and the calculation of who has VOTING RIGHTS (`eligible_voters(assembly)`, see [Electorate](#electorate)) are **two fully independent functions**, by design. `send_convocation_job` no longer calls `eligible_voters()`: it receives `recipient_ids` already resolved by the route and sends only to those. A member can have full statutory voting rights and not receive the PEC (if staff pick a different target, e.g. a single user or a showcase role), and a convocation recipient may have no voting rights at all (e.g. `target_type='all'` also includes members with an expired membership fee). Actual voting rights remain calculated **only** by `eligible_voters(assembly)` when the session opens (`open_assembly`), and this feature does not change that.

## Known limitations

- **No automatic reading of PEC receipts**: the system only records the send (accepted by the SMTP server) and the outcome in the log. Acceptance/delivery PEC receipts must be checked manually on the dedicated webmail; there is no IMAP integration.
- **No differentiated voting per single delegation**: whoever votes (for themselves or as a delegate) casts a single choice, automatically applied to all delegators they represent. You cannot vote "in favor" for yourself and "against" for a specific delegator.
- **No mixed quorum within the same session**: `assembly_type` is unique for the whole assembly. Items with different statutory thresholds (e.g. an ordinary item and a bylaws-amendment item) require two separate assemblies; two quorum types cannot be handled in a single session.
- **Convocation recipient selector, event filter not populated**: the reusable component (`_target_audience_selector.html`) also exposes `target_type='event_upcoming'/'event_past'`, but the assembly convocation page does not pass event lists (of little use for a members' communication). Selecting it shows an empty event select and the submit is blocked by the standard error message ("Seleziona un evento."), without crashing.
