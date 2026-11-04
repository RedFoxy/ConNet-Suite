# GDPR anonymization (right to erasure)

*[Leggi in italiano](README-GDPR.md)*

## Table of contents

1. [What it is and why](#what-it-is-and-why)
2. [Legal framework: what can be erased and what cannot](#legal-framework-what-can-be-erased-and-what-cannot)
3. [How to use it - correct step-by-step procedure](#how-to-use-it---correct-step-by-step-procedure)
4. [What happens to the data, in detail](#what-happens-to-the-data-in-detail)
5. [Guard rails - when the operation is rejected](#guard-rails---when-the-operation-is-rejected)
6. [Attachments to the request (written proof, board resolution)](#attachments-to-the-request-written-proof-board-resolution)
7. [The GDPR register - how to find an anonymized person again](#the-gdpr-register---how-to-find-an-anonymized-person-again)
8. [What it does NOT do](#what-it-does-not-do)
9. [Permissions and audit trail](#permissions-and-audit-trail)
10. [Database models involved](#database-models-involved)
11. [Operational mistakes to avoid](#operational-mistakes-to-avoid)
12. [Verified guarantees on already-executed anonymization](#verified-guarantees-on-already-executed-anonymization)

---

## What it is and why

When a member or user requests deletion of their account and personal data (art. 17 GDPR, right to erasure), the system **cannot delete everything**: fiscal documents, credit ledger movements and RUNTS reporting are retained by legal obligation or legitimate interest. This feature anonymizes what does not need to be retained, leaves untouched what the law requires to be retained, and keeps a separate, access-restricted register so the fiscal records of a now-anonymous person can be found again later.

It answers a documented GDPR request. Do not use it as a generic account-deletion tool or to clean up inactive accounts or duplicates.

---

## Legal framework: what can be erased and what cannot

The right to erasure (art. 17 GDPR) is not absolute, and in our case it conflicts with:

- **Fiscal/accounting retention obligation** (art. 17.3.b GDPR, art. 2220 Italian Civil Code, e-invoicing regulations): paid orders, receipts, and credit ledger movements must be retained for **10 years** from issuance.
- **RUNTS reporting obligation** (Legislative Decree 117/2017, Italian Third Sector Code): whoever created/closed an accounting entry must remain traceable.
- **Legitimate interest in security** (art. 6.1.f GDPR): disciplinary/security notes on a user (e.g. reasons for removal from an event) can be useful for the future security of members/staff, so they are not deleted along with the rest.

Making a full "spare" backup of the data first, "just in case", **is neither foreseen nor correct**: it would duplicate the data being erased somewhere else, in violation of the data minimization principle (art. 5.1.c). The only legitimate retentions are the ones listed above, already accounted for in the system.

---

## How to use it - correct step-by-step procedure

### Prerequisites

- You are logged in with an account holding the `admin.all` permission (only the `Admin` role).
- You have a written reference of the request (email, ticket, message): it is needed to fill in "channel/reference" and, ideally, as an attachment.
- You have verified the person has no pending situations (see [Guard rails](#guard-rails---when-the-operation-is-rejected)); if they do, these must be resolved BEFORE proceeding.

### Steps

1. Go to `/admin/users/<user_id>/actions` (**Actions** tab of the user detail, since v1.82.0).
2. In the "Member Actions" card the red "Anonymize account (GDPR)" button is in the right column (visible only with `admin.all`); the reason typed on the left prefills "Reason/notes" in the confirmation.
3. Click "Anonymize account (GDPR)": a confirmation modal opens. If the operation is refused (wrong username, missing channel, guard rail) you return to the Actions tab.
4. Fill in:
   - **Request channel/reference** (e.g. "Email dated 10/08/2026")
   - **Reason/notes** (e.g. "Explicit data deletion request via email")
   - **Confirmation username**: type the user's exact username; the button stays disabled until it matches. This prevents accidental clicks on an irreversible operation.
5. Click "Anonymize permanently".
6. You are redirected to the detail page of the record just created. From here you can attach the user's written request right away and, once available, the Board of Directors' resolution/confirmation (see [Attachments](#attachments-to-the-request-written-proof-board-resolution)).
7. Reply to the person confirming the anonymization, stating which categories of data remain retained by legal obligation and for how long (10 years for fiscal data).

### If the operation is rejected

The flash message lists what needs to be resolved (e.g. "The user has 1 non-finalized order(s)"). Resolve that situation, for instance by cancelling or completing the pending order, and try again. The guard rails cannot be forced or bypassed, by design: with pending situations still open the system state would become inconsistent (for example an "in progress" order whose holder no longer exists).

---

## What happens to the data, in detail

Everything happens in a single transaction: either it all succeeds, or nothing changes (full rollback, including the archive already written to disk).

The system never transfers data to third parties or outside its own database. There are four operations: it **permanently deletes** what does not need to be retained (physical files, non-fiscal rows), **anonymizes in place** what must remain as a row for referential integrity but without personal content, **leaves untouched** what the law requires to be retained, and **creates** the ZIP archive and the register row.

### Gets ANONYMIZED in place (the row stays, the personal content does not)

- **`User`**: username → `deleted_user_<id>`, email → `deleted_user_<id>@connet.local`, password invalidated, `is_verified=False`, sessions invalidated, roles removed, `telegram_chat_id`/refund data (`refund_iban`, `refund_iban_holder`, `refund_paypal_email`) cleared, account deactivation reason (`account_disabled_reason`, free text written by staff) cleared; deactivation status and date are kept. `UserProfile.admin_rejection_reason` is not cleared: it holds the resignation/expulsion reason read by the members register, a record with legal value.
- **All historical versions of `UserProfile`**, not just the active one (the history exists because admission applications are versioned): first name, last name, date of birth, tax code, address, phone, allergies, public profile data (bio, photo), `card_token` (the membership card "PIN") are cleared or replaced with placeholders. `id_member` (the membership number, public and already printed on physical badges) **remains unchanged on purpose**: it is needed to reconcile historical badge scans, and it is a public identifier, not a secret.

  **Uniqueness, also against already-anonymized users**: `id_member` does NOT have a `UNIQUE` constraint at the database level. That option was considered and rejected, because `UserProfile.clone_for_update()` intentionally copies the same `id_member` onto every new profile version of the same person (versioning), so multiple rows with the same `id_member` for the same user are normal. Uniqueness **across different users** is guaranteed at the application level by `UserProfile.generate_identifiers()`: before assigning a new number it checks `UserProfile.query.filter_by(id_member=candidate).first()` against **all** rows of the `user_profiles` table, with no filter on `is_latest` or on an "anonymized" state (which does not exist as a column). The membership number of an anonymized person remains in the table (by design, see above) and this check finds it just like an active member's, so **it is never reassigned to someone else**, whether or not the original holder was anonymized. This guarantee was verified directly against the database, see [Verified guarantees on already-executed anonymization](#verified-guarantees-on-already-executed-anonymization).
- **`EventBadge`**: badge text fields (fursona, real name, etc.) cleared; the associated physical files are deleted instead, see below.
- **`EventRoom.owner_note`** (v1.83.0): the private note of the rooms the user owns (free text meant for phone number, share payment details, codes) is cleared. The rest of the room is kept (stay history).
- **`SystemLog`/`BadgeScanLog`**: the IP address linked to the user is truncated. Wherever the user appeared as the "target" of a staff action, the label becomes the already-anonymized identity, never the original username, so it is not reintroduced into a log with wider visibility (see [Permissions](#permissions-and-audit-trail)). The free text written by staff about the user is also cleared from the JSON `details`: `motivazione` of `user.disable`/`user.enable` and `checkin_notes` of `event.checkin.revoke` (entries whose `details.user_id` is the user); the entries themselves remain.

### Gets permanently DELETED (optional data, no retention obligation)

- **`UserSocial`, `Notification`**: rows deleted.
- **Physical badge files** (uploaded photo, rendered image) and **residual public files under `/static`** (cached PDF receipts, PDF tickets, event QR codes): deleted from disk. They are regenerable caches, not the legal fiscal document.

### Gets REGENERATED (rebuilt from scratch without the personal data)

- **Participants page (06/10/2026)**: an anonymized user (`User.is_gdpr_anonymized`) is treated like a user without public profile or fursuit. They are listed among the "mystery" participants, absent from fursuits, and shown in the staff section as a card without name or link. `deleted_user_<id>` never appears on public pages.
- **Public event participant snapshot**: if the user appeared with a public name/username in an HTML snapshot already generated for an event they took part in (as a ticket + public role, fursuiter, or staff group member), the file is regenerated from the already-anonymized data and the name disappears. If the user never appeared with a name (e.g. a plain ticket buyer, always shown in anonymous form), the file is not touched.
- **Photo copies in participant snapshots**: the person's avatar, fursuit and badge photos copied into the snapshots' `img/` folders are always deleted (`remove_user_snapshot_images`), even if regenerating an event fails.

### Is NEVER touched (legal obligation / legitimate interest)

- **`Order`** (orders): status, amount and payment method remain intact, since it is an accounting record. Only the 3 bank-data fields related to refunds are cleared (`refund_iban`, `refund_iban_holder`, `refund_paypal_email`), because those are personal banking data, not immutable fiscal data.
- **`Receipt`** (fiscal receipts): never modified. They contain the frozen snapshot of the buyer's data at the time of payment, which is the document the law requires to be retained for 10 years.
- **`CreditLedgerEntry`** (residual credit movements): append-only ledger, never modified for any reason.
- **`RuntsExpense`, `RuntsIncomeOverride`, `RuntsFiscalYear`**: RUNTS reporting data.
- **`UserNote`**: disciplinary/security notes, kept by explicit decision for the legitimate interest in the future security of members/staff.
- **`assembly_*` tables** (`Assembly`, `AssemblyAttendee`, `AssemblyDelegation`, `AssemblyVote`, `AssemblyMinutes`, `AssemblyConvocationLog`, etc.): never touched by GDPR anonymization. A reference to an anonymized user in minutes, an attendance/delegation row, or a convocation log stays an FK pointing at the anonymized user, which in turn exposes the standard post-anonymization data (e.g. name "Utente Anonimizzato #N"). This matches the legal retention requirement for corporate governance documents: assembly minutes are a corporate act, not disposable personal data. The decision was made by analogy with `Order`/`Receipt` above, but has never been explicitly validated for this module. If the need ever arises to selectively anonymize free text inside minutes (e.g. `AssemblyMinutes.discussion_notes` may name a member by name in prose who is no longer anonymous in the text), treat it as a separate decision, not one inferred from this note.
- **`InfopointLivePhoto`** (Live photos sent from the bot to the infopoints, v1.128.0): evidence of the sending, never deleted. In the same transaction all of the user's photos (also those already rejected) get `gdpr_hidden_at`, without touching status and moderation fields (evidence of who decided and when); after the commit the public copy leaves `static/`, the TVs update and the moderation messages on Telegram become "🔒 Photo removed (privacy request)" with no buttons and no personal data. Rows and originals (private storage) are kept, with `display_name`, caption and Telegram chat; rows with `gdpr_hidden_at` are excluded from the TVs, the admin gallery (filters and counts), its routes (404) and moderation on Telegram. Details in `README-INFOPOINT_EN.md`, "Live photos › GDPR".

### What gets generated

- A **ZIP archive** containing everything that remains legally retained regarding that person (PDF receipts, order export in JSON, security logs, Live photos: `live_photos.json` with the sending data and the originals in `live_photos/`), saved to a private server folder (never under `/static`, never publicly reachable). The path is resolved by `storage_path('private_gdpr_archives', ...)` (`app/utils/storage.py`): in normal production and development it stays under the app root, while under the test suite it resolves under `STORAGE_ROOT`, an isolated folder. A test that creates and deletes a GDPR archive therefore never touches real files, even if the user/request ID happens to match a real one.
- A row in the **GDPR register** (`GdprErasureRequest`) with the *original* username/email/member ID (before anonymization). It is the only place where this information survives, visible only to those with `admin.all`.

---

## Guard rails - when the operation is rejected

Anonymization is **rejected** (no changes to the DB) if, at the time of the request, the user:

- has orders in a non-finalized state (`pending_payment`, `pending_approval`, `pending_membership`, `pending_cancellation`);
- has an active refund lock (`RefundLock`);
- has an admission/profile-change application under review (`pending` status);
- has a pending room invite, or owns a room with other active occupants;
- has a pending transfer/cancellation/date-change/room-type-change request;
- has already been anonymized (idempotency: the operation cannot be run twice on the same user);
- is the account of the person performing the operation (an admin cannot anonymize themselves).

Each of these conditions must be resolved manually before retrying: there is no flag to bypass them.

---

## Attachments to the request (written proof, board resolution)

From the record's detail page (reachable right after execution, or later from the register) you can attach supporting documents to the request:

- **Allowed formats**: PDF and images (`pdf`, `jpg`, `jpeg`, `png`).
- **Maximum size**: 10 MB per file (application-wide limit).
- You can attach the user's original written request (exported email, screenshot) and, once available, the Board of Directors' resolution/confirmation authorizing the operation.
- Every upload, download or deletion of an attachment is tracked in the audit log (`SystemLog`), since these files contain personal data of the anonymized person.
- Attachments can be deleted (to correct wrong uploads) and there is no limit on the number of files per record.

You don't need to attach everything right away: you can return to the detail page at any time (e.g. when the board resolution arrives) to complete the documentation.

---

## The GDPR register - how to find an anonymized person again

The admin menu (same location as the "Activity Log") has a "GDPR Anonymization Register" entry, also reachable at `/admin/gdpr-erasure-requests`.

- You can **search by the person's original username, email, or membership number (member ID)**. These are the only identifiers that survive anonymization, visible only to those with `admin.all`.
- From each row you can open the detail view (request data, attachments) and download the ZIP archive with everything that remains legally retained, to answer a future request from the person themselves or from the Italian Revenue Agency (Agenzia delle Entrate).

The register is **permanent**: there is no way, and there must be none, to delete a row from it, otherwise the traceability the feature is meant to provide would be lost.

---

## What it does NOT do

- It does not physically delete the account: `User`/`UserProfile` remain as rows in the DB, with personal data cleared. Instead of a `DELETE` it does a targeted overwrite, because physical deletion would break referential integrity of `Order`, `EventBadge`, `CreditLedgerEntry`, and the other tables that reference the user with `NOT NULL` FKs.
- Free-form applications (Dealer's Den, Panel, Volunteers) stay out of scope, since they have no direct FK link to the user in the database. If the person submitted one of these with their own data, it has to be handled separately and manually.
- Data portability (art. 20 GDPR) is not a self-service function for the end user: the generated archive is for internal staff use, not a "download your data" panel.
- It sends no automatic communication to the person: staff reply to the request manually, on the same channel it arrived through.
- It is not a backup: it does not generate or keep a "spare" copy beyond what legal obligations already require (see above).

---

## Permissions and audit trail

- All routes (execution, register, detail, attachments) require the **`admin.all`** permission, with no alternative and no weaker granular permission.
- Every execution sends a Telegram DM to `admin.all` users only (not to the general Staff group), so the operation is visible immediately without widening it to all staff.
- Every access to residual data (archive download, attachment upload/download/deletion) is logged in `SystemLog`, but **never with the original username/email** in the label: `SystemLog` is readable with the `system.audit` permission, which is broader than `admin.all`, so the pre-anonymization identity remains visible only in the dedicated GDPR register.

---

## Database models involved

| Model | Role |
|---|---|
| `User`, `UserProfile` | Account and personal data - anonymized |
| `EventBadge` | Event badge - text fields anonymized, physical files deleted |
| `EventRoom` | Rooms owned by the user - only `owner_note` cleared |
| `UserSocial`, `Notification` | Deleted |
| `SystemLog`, `BadgeScanLog` | Audit trail - IP truncated, labels anonymized where the user is the target |
| `Order`, `Receipt`, `CreditLedgerEntry` | Fiscal/accounting records - **never touched** (except the 3 bank fields on `Order`) |
| `RuntsExpense`, `RuntsIncomeOverride`, `RuntsFiscalYear` | RUNTS reporting - **never touched** |
| `UserNote` | Disciplinary/security notes - **never touched** |
| `GdprErasureRequest` | Permanent register: original identities (username/email/member ID), reason, who performed it, archive path, `pending_physical_cleanup` (files/folders still to be physically deleted, see below) |
| `GdprErasureAttachment` | Attachments to the record (written request, board resolution) |

Code: `app/services_gdpr.py` (logic: guard rails, anonymization, archive, snapshot regeneration, `retry_pending_gdpr_cleanup()`), `app/blueprints/admin/users.py` (routes), `app/telegram_service.py` (`notify_admins_telegram_alert`), `app/email_service.py` (`send_gdpr_cleanup_failed_alert`), `app/models/user.py` (`GdprErasureRequest`, `GdprErasureAttachment`), `app/cron.py` (Task 9), `app/utils/storage.py` (`storage_path()`, archive/attachment isolation under the test environment).

---

## Resilience to crashes/interruptions during anonymization

`gdpr_anonymize_user()` follows the "commit-then-delete" pattern: DB anonymization (username, email, profile fields, etc.) goes into a single atomic commit, and only after that commit succeeds is the physical deletion of files (avatar, receipt/ticket caches, QR code) attempted. A rollback therefore can't leave a column pointing to a file that has already vanished, nor a deleted file with no trace in the DB.

What happens if the process is interrupted (crash, kill, power loss) at each point:

- **Before the DB commit**: the exception is caught, the transaction rolls back, and the one artifact outside the transaction (the ZIP archive just written) is removed. No data lost, no leftovers.
- **After the DB commit, before or during physical deletion**: `pending_physical_cleanup` comes into play. It is a JSON list of files/folders still to be deleted, written **in the same transaction** as the main commit. A separate commit would not work: a crash between the two would leave the leftover untracked. If the process is interrupted here, the DB remains correctly anonymized and this column is the only trace of what is missing. It is needed because, once the profile is anonymized, the original file names (e.g. `profile.public_avatar`) can no longer be reconstructed from the DB.
- **Cron Task 9** (`app/cron.py`, runs `retry_pending_gdpr_cleanup()`) retries deletion for every row with `pending_physical_cleanup` still set, and clears the column when it succeeds. If the failure persists after the retry (then it is not a crash but an underlying issue: permissions, full disk, read-only filesystem), it alerts via email (`MAIL_LOGS`, with automatic fallback to `MAIL_SALES` if `MAIL_LOGS` is not configured) and via Telegram (the aggregated end-of-cron channel, the same one used by the other tasks).

No interruption scenario loses DB data or files irrecoverably: the worst case is a physical leftover that is detected and reported automatically.

---

## Operational mistakes to avoid

- **The "channel/reference" field is not optional.** It records when and how the request arrived: don't run the operation without filling it in with an actual written reference.
- **Don't force the guard rails** by editing the database manually. If a guard rail blocks the operation, resolve the underlying situation (pending order, room invite, etc.) through the normal path for that domain.
- **Rows in the GDPR register don't get deleted** (`GdprErasureRequest`): they are the only recovery point for the original identity and must be retained for as long as the fiscal data they refer to (10 years).
- **Don't run the operation twice "to be safe"**: idempotency already blocks it, but if it were bypassed manually it would create a second register row with an already-anonymized identity, losing the original reference.
- **Be careful with database migrations**: any future change to the schema of these tables must be generated with `python upgrade-db.py --migrate` **only on a correctly initialized database**. On a local DB that has never been fully migrated, this command can trigger an auto-healing function that collapses the existing migration history. If in doubt about the state of an environment, first verify with `python upgrade-db.py` (without `--migrate`) that the output does not mention "corrupted history"/"backup".

---

## Verified guarantees on already-executed anonymization

When a profile is anonymized:

1. **The public event snapshot is regenerated correctly.** If the anonymized user was a member of one or more `EventStaffGroup` or had an `EventBadge` linked to an event, the public snapshot file (`static/snapshots/events/<year>/<event_id>/<language>.html`) shows the already-anonymized identity (`deleted_user_<id>`) instead of the original name/username wherever the user appeared. After regeneration no trace of the real name remains in the public snapshot.
2. **The `id_member` of an anonymized user is never reassigned to another member.** The membership number of an anonymized person remains in the database by design (see above). The uniqueness check in `UserProfile.generate_identifiers()` queries **all** rows of `user_profiles` with no filter on anonymization state, so an `id_member` already in use, even by an anonymized user, always counts as taken and cannot go to a new member. The database has no `UNIQUE` constraint on the column (a deliberate choice, because profile versioning copies the same `id_member` onto multiple rows of the same person); uniqueness **across different people** is guaranteed only at the application level by this check.
3. **No `id_member` is shared between different users.** An aggregation check on `user_profiles` (`GROUP BY id_member HAVING COUNT(DISTINCT user_id) > 1`) must always return zero rows: the only rows sharing an `id_member` are the historical versions of the same user (correct behavior, due to versioning), never two different people.

**Technical note on historical cases**: the earliest runs of this feature, before the `original_id_member` field on the register and automatic participant-snapshot regeneration existed, may have `GdprErasureRequest.original_id_member` set to `NULL` (it was not saved back then) while still being consistent. In those cases the snapshot was already clean because a later (re)generation re-read the already-anonymized data, without the automatic regeneration function introduced afterward. For every anonymization run by the current versions onward, both guarantees are covered directly by the code.
