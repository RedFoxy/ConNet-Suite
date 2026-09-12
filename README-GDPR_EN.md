# GDPR Anonymization (Right to Erasure) - Technical Documentation

*[Leggi in italiano](README-GDPR.md)*

## Table of Contents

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

When a member or user requests deletion of their account and personal data (art. 17 GDPR, right to erasure), the system **cannot delete everything**: fiscal documents, credit ledger movements and RUNTS reporting must be retained by legal obligation or legitimate interest. The feature described here manages that trade-off: it **anonymizes** what does not need to be retained, **leaves untouched** what legal obligation requires to be retained, and keeps a **separate, access-restricted register** so the fiscal records of a now-anonymous person can be found again in the future.

It is not a generic account-deletion feature. It responds to a documented GDPR request - not to "clean up" inactive accounts or duplicates.

---

## Legal framework: what can be erased and what cannot

The right to erasure (art. 17 GDPR) is not absolute, and in our case it conflicts with:

- **Fiscal/accounting retention obligation** (art. 17.3.b GDPR, art. 2220 Italian Civil Code, e-invoicing regulations): paid orders, receipts, and credit ledger movements must be retained for **10 years** from issuance.
- **RUNTS reporting obligation** (Legislative Decree 117/2017, Italian Third Sector Code): whoever created/closed an accounting entry must remain traceable.
- **Legitimate interest in security** (art. 6.1.f GDPR): disciplinary/security notes on a user (e.g. reasons for removal from an event) can be useful for the future security of members/staff, so they are not deleted along with the rest.

**It is neither foreseen nor correct** to make a full "spare" backup of the data before deleting it, "just in case": that would be the exact opposite of what erasure is for, duplicating data elsewhere in violation of the data minimization principle (art. 5.1.c). The only legitimate retentions are the ones listed above, already accounted for in the system.

---

## How to use it - correct step-by-step procedure

### Prerequisites

- You are logged in with an account holding the `admin.all` permission (only the `Admin` role).
- You have a written reference of the request (email, ticket, message) - needed to fill in "channel/reference" and, ideally, as an attachment.
- You have verified the person has no pending situations (see [Guard rails](#guard-rails---when-the-operation-is-rejected)) - if they do, these must be resolved BEFORE proceeding.

### Steps

1. Go to `/admin/users/<user_id>/profile`.
2. Scroll down to the red **"GDPR Zone - Right to Erasure"** card (visible only with `admin.all`).
3. Click **"Anonymize account (GDPR)"** → a confirmation modal opens.
4. Fill in:
   - **Request channel/reference** (e.g. "Email dated 10/08/2026")
   - **Reason/notes** (e.g. "Explicit data deletion request via email")
   - **Confirmation username**: you must type the exact username of the user - the button stays disabled until it matches. This prevents accidental clicks on an irreversible operation.
5. Click **"Anonymize permanently"**.
6. You are redirected to the **detail page** of the record just created: from here you can immediately attach the user's written request and, once available, the Board of Directors' resolution/confirmation (see [Attachments](#attachments-to-the-request-written-proof-board-resolution)).
7. Reply to the person confirming the anonymization, specifying which categories of data remain retained by legal obligation and for how long (10 years for fiscal data).

### If the operation is rejected

The flash message shows the exact list of what needs to be resolved (e.g. "The user has 1 non-finalized order(s)"). Resolve that specific situation - cancel or complete the pending order, for instance - and try again. There is no way to force or bypass the guard rails: that's a deliberate choice, because forcing the operation while pending situations are still open would leave the system state inconsistent (an "in progress" order whose holder no longer exists, say).

---

## What happens to the data, in detail

Everything happens in a single transaction: either it all succeeds, or nothing changes (full rollback, including the archive already written to disk).

The system never "moves" data from one place to another, in the sense of transferring it to third parties or outside its own database. There are four possible operations: it **permanently deletes** what does not need to be retained (physical files, non-fiscal rows), **anonymizes in place** what must remain as a row for referential integrity but without the personal content, **leaves untouched** what legal obligation requires, and **creates new** records - the ZIP archive, the register row - where nothing existed before to move.

### Gets ANONYMIZED in place (the row stays, the personal content does not)

- **`User`**: username → `deleted_user_<id>`, email → `deleted_user_<id>@connet.local`, password invalidated, `is_verified=False`, sessions invalidated, roles removed, `telegram_chat_id`/refund data (`refund_iban`, `refund_iban_holder`, `refund_paypal_email`) cleared.
- **All historical versions of `UserProfile`** (not just the active one - there is a history due to profile versioning of admission applications): first name, last name, date of birth, tax code, address, phone, allergies, public profile data (bio, photo), `card_token` (the membership card "PIN") → all cleared or replaced with placeholders. `id_member` (the membership number, public and already printed on physical badges) **remains unchanged on purpose**: it is needed to reconcile historical badge scans, and it is a public identifier, not a secret.

  **Uniqueness guarantee, EVEN against already-anonymized users**: `id_member` does NOT have a `UNIQUE` constraint at the database level - this was deliberately evaluated and rejected, because `UserProfile.clone_for_update()` intentionally copies the same `id_member` onto every new profile version of the same person (versioning), so multiple rows with the same `id_member` for the same user are normal. Uniqueness **across different users** is guaranteed at the application level by `UserProfile.generate_identifiers()`, which before assigning a new number checks `UserProfile.query.filter_by(id_member=candidate).first()` against **all** rows of the `user_profiles` table, with NO filter at all - neither on `is_latest`, nor on any "anonymized" state (which does not exist as a column). This means the membership number of an anonymized person still remains in the table (by design, see above) and continues to be found by this check exactly like that of an active member: **it is never reassigned to someone else**, regardless of whether the original holder was anonymized or not. This is not a theoretical deduction: it is a guarantee verified directly against the database, see [Verified guarantees on already-executed anonymization](#verified-guarantees-on-already-executed-anonymization).
- **`EventBadge`**: badge text fields (fursona, real name, etc.) cleared (the associated physical files are instead deleted, see below).
- **`SystemLog`/`BadgeScanLog`**: the IP address linked to the user is truncated; wherever the user appeared as the "target" of a staff action, the label is replaced with the already-anonymized identity (never the original username, so as not to reintroduce it into a log with wider visibility - see [Permissions](#permissions-and-audit-trail)).

### Gets permanently DELETED (optional data, no retention obligation)

- **`UserSocial`, `Notification`**: rows deleted.
- **Physical badge files** (uploaded photo, rendered image) and **residual public files under `/static`**: cached PDF receipts, PDF tickets, event QR codes - deleted from disk (they are all regenerable caches, not the legal fiscal document).

### Gets REGENERATED (rebuilt from scratch without the personal data)

- **Public event participant snapshot**: if the user appeared with a public name/username in an HTML snapshot already generated for an event they took part in (as a ticket + public role, fursuiter, or staff group member), the file is regenerated by reading the already-anonymized data, so the name no longer appears. If the user never appeared with a name (e.g. a plain ticket buyer, always shown in anonymous form), the file is not touched.

### Is NEVER touched (legal obligation / legitimate interest)

- **`Order`** (orders): status, amount, payment method remain intact - it is an accounting record. Only the 3 bank-data fields related to refunds are cleared (`refund_iban`, `refund_iban_holder`, `refund_paypal_email`), because those are personal banking data, not immutable fiscal data.
- **`Receipt`** (fiscal receipts): never modified. They contain the frozen snapshot of the buyer's data at the time of payment - exactly the document the law requires to be retained for 10 years.
- **`CreditLedgerEntry`** (residual credit movements): append-only ledger, never modified for any reason.
- **`RuntsExpense`, `RuntsIncomeOverride`, `RuntsFiscalYear`**: RUNTS reporting data.
- **`UserNote`**: disciplinary/security notes - explicit decision to retain them for the legitimate interest in the future security of members/staff.

### What gets generated

- A **ZIP archive** containing everything that remains legally retained regarding that person (PDF receipts, order export in JSON, security logs), saved to a private server folder (never under `/static`, never publicly reachable).
- A row in the **GDPR register** (`GdprErasureRequest`) with the *original* username/email/member ID (before anonymization) - the only place where this information survives, and only for those with `admin.all`.

---

## Guard rails - when the operation is rejected

Anonymization is **rejected** (no changes to the DB) if the user has, at the time of the request:

- Orders in a non-finalized state (`pending_payment`, `pending_approval`, `pending_membership`, `pending_cancellation`).
- An active refund lock (`RefundLock`).
- An admission/profile-change application under review (`pending` status).
- A pending room invite, or is the owner of a room with other active occupants.
- A pending transfer/cancellation/date-change/room-type-change request.
- **Has already been anonymized previously** (idempotency: the operation cannot be run twice on the same user).
- **Is the account of the person performing the operation** (an admin cannot anonymize themselves).

Each of these conditions must be resolved manually before retrying - there is no flag to bypass them.

---

## Attachments to the request (written proof, board resolution)

From the record's detail page (reachable immediately after execution, or at any later time from the register) you can attach supporting documents to the request:

- **Allowed formats**: PDF and images (`pdf`, `jpg`, `jpeg`, `png`).
- **Maximum size**: 10 MB per file (application-wide limit).
- You can attach the **user's original written request** (exported email, screenshot) and, once available, the **Board of Directors' resolution/confirmation** authorizing the operation.
- Every upload/download/deletion of an attachment is tracked in the audit log (`SystemLog`), consistent with the fact that these files contain personal data of the anonymized person.
- Attachments can be deleted (to correct erroneous uploads) but there is no limit on the number of files per record.

There is no need to attach anything immediately: you can return to the detail page at any future time (e.g. when the board resolution arrives) to complete the documentation.

---

## The GDPR register - how to find an anonymized person again

The admin menu (same location as the "Activity Log") has an entry **"GDPR Anonymization Register"**, also reachable directly at `/admin/gdpr-erasure-requests`.

- You can **search by the person's original username, email, or membership number (member ID)** - these are the only identifiers that survive anonymization, visible only to those with `admin.all`.
- From each row you can open the **detail view** (request data, attachments) and download the **ZIP archive** with everything that remains legally retained - useful if in the future you need to respond to a request from the person themselves or from the Italian Revenue Agency (Agenzia delle Entrate).

This register is designed to remain **permanent**: there is (and must be) no way to delete a row from here, otherwise the traceability that the feature itself exists to guarantee would be lost.

---

## What it does NOT do

- It does not physically delete the account: `User`/`UserProfile` remain as rows in the DB, just with personal data cleared. It is not a `DELETE`, it is a targeted overwrite - physically deleting would break referential integrity of `Order`, `EventBadge`, `CreditLedgerEntry`, and other tables that reference the user with `NOT NULL` FKs.
- Free-form applications (Dealer's Den, Panel, Volunteers) stay out of scope, since they have no direct FK link to the user in the database. If the person submitted one of these with their own data, it has to be handled separately and manually.
- Data portability (art. 20 GDPR) is not offered as a self-service function for the end user: the generated archive is for internal staff use, not a "download your data" panel for users.
- No communication goes out automatically to the person: replying to the request remains a manual staff action, on the same channel it arrived through.
- It is not a backup: it does not generate or keep a "spare" copy beyond what is already required by legal obligations (see above).

---

## Permissions and audit trail

- All routes (execution, register, detail, attachments) require the **`admin.all`** permission - no alternative, no weaker granular permission.
- Every execution sends a **Telegram DM to `admin.all` users only** (not to the general Staff group) - immediate visibility into such a sensitive operation without widening it to all staff.
- Every access to residual data (archive download, attachment upload/download/deletion) is logged in `SystemLog`, but **never with the original username/email** in the label - `SystemLog` is readable with the `system.audit` permission, which is broader than `admin.all`, so the pre-anonymization identity remains visible only in the dedicated GDPR register.

---

## Database models involved

| Model | Role |
|---|---|
| `User`, `UserProfile` | Account and personal data - anonymized |
| `EventBadge` | Event badge - text fields anonymized, physical files deleted |
| `UserSocial`, `Notification` | Deleted |
| `SystemLog`, `BadgeScanLog` | Audit trail - IP truncated, labels anonymized where the user is the target |
| `Order`, `Receipt`, `CreditLedgerEntry` | Fiscal/accounting records - **never touched** (except the 3 bank fields on `Order`) |
| `RuntsExpense`, `RuntsIncomeOverride`, `RuntsFiscalYear` | RUNTS reporting - **never touched** |
| `UserNote` | Disciplinary/security notes - **never touched** |
| `GdprErasureRequest` | Permanent register: original identities (username/email/member ID), reason, who performed it, archive path, `pending_physical_cleanup` (files/folders still to be physically deleted, see below) |
| `GdprErasureAttachment` | Attachments to the record (written request, board resolution) |

Code: `app/services_gdpr.py` (logic: guard rails, anonymization, archive, snapshot regeneration, `retry_pending_gdpr_cleanup()`), `app/blueprints/admin/users.py` (routes), `app/telegram_service.py` (`notify_admins_telegram_alert`), `app/email_service.py` (`send_gdpr_cleanup_failed_alert`), `app/models/user.py` (`GdprErasureRequest`, `GdprErasureAttachment`), `app/cron.py` (Task 9).

---

## Resilience to crashes/interruptions during anonymization

`gdpr_anonymize_user()` follows the "commit-then-delete" pattern: DB anonymization (username, email, profile fields, etc.) goes into a single atomic commit, and only after that commit succeeds is the physical deletion of files (avatar, receipt/ticket caches, QR code) attempted. That way a rollback can't leave a column pointing to a file that has already vanished, nor a deleted file with no trace in the DB.

What happens if the process is interrupted - crash, kill, power loss - at each possible point:

- **Before the DB commit**: the exception is caught, the transaction rolls back, and the one artifact outside the transaction (the ZIP archive just written) is removed. No data lost, no leftovers.
- **After the DB commit, before/during physical deletion**: this is where `pending_physical_cleanup` comes into play - a JSON list of files/folders still to be deleted, written **in the same transaction** as the main commit (not in a separate commit: a crash between the two would leave the leftover untracked). If the process is interrupted here, the DB remains correctly anonymized and this column survives as the only trace of what is missing - essential because, once the profile is anonymized, the original file names (e.g. `profile.public_avatar`) can no longer be reconstructed from the DB.
- **Cron Task 9** (`app/cron.py`, runs `retry_pending_gdpr_cleanup()`) automatically retries deletion for every row with `pending_physical_cleanup` still set, and clears the column when it succeeds. If the failure persists even after the retry (not a crash: an underlying issue - permissions, full disk, read-only filesystem), it alerts both via email (`MAIL_LOGS`, with automatic fallback to `MAIL_SALES` if `MAIL_LOGS` is not configured) and via Telegram (the aggregated end-of-cron channel, the same one used by all other tasks).

In no interruption scenario is data, DB or files, lost irrecoverably: the worst case is a physical leftover that gets automatically detected and reported, never a silent one.

---

## Operational mistakes to avoid

- **The "channel/reference" field is not optional.** It exists to leave a trace of when and how the request arrived - don't run the operation without filling it in with an actual written reference.
- **Don't force the guard rails** by manually editing the database to bypass them. If a guard rail blocks the operation, the underlying situation (pending order, room invite, etc.) gets resolved through the normal path for that domain, not worked around.
- **Rows in the GDPR register don't get deleted** (`GdprErasureRequest`): it's the only recovery point for the original identity, and must be retained for as long as the fiscal data it refers to (10 years).
- **Running the operation twice "to be safe" doesn't help and should be avoided**: it's already blocked by idempotency, but if ever bypassed manually it would create a second register row with an already-anonymized identity, losing the original reference.
- **Be careful with database migrations**: any future change to the schema of these tables must be generated with `python upgrade-db.py --migrate` **only on a correctly initialized database**. On a local DB that has never been fully migrated, this command can trigger an auto-healing function that collapses the existing migration history; if in doubt about the state of an environment, first verify with `python upgrade-db.py` (without `--migrate`) that the output does not mention "corrupted history"/"backup".

---

## Verified guarantees on already-executed anonymization

The system guarantees that, when a profile is anonymized:

1. **The public event snapshot is regenerated correctly.** If the anonymized user appeared as a member of one or more `EventStaffGroup` or had an `EventBadge` linked to an event, the public snapshot file (`static/snapshots/events/<year>/<event_id>/<language>.html`) shows the already-anonymized identity (`deleted_user_<id>`) instead of the original name/username, at every point where the user appeared - no trace of the real name remains in the public snapshot after regeneration.
2. **The `id_member` of an anonymized user is never reassigned to another member.** The membership number of an anonymized person remains in the database by design (see above). The uniqueness check applied by `UserProfile.generate_identifiers()` queries **all** rows of `user_profiles` with no filter on anonymization state, so an `id_member` already in use - even by an anonymized user - is always considered taken and cannot be assigned to a new member. At the database level there is no `UNIQUE` constraint on the column (a deliberate choice, because profile versioning intentionally copies the same `id_member` onto multiple rows of the same person); uniqueness **across different people** is guaranteed exclusively at the application level by this check.
3. **No `id_member` is ever shared between different users.** An aggregation check on `user_profiles` (`GROUP BY id_member HAVING COUNT(DISTINCT user_id) > 1`) must always return zero rows: the only rows sharing an `id_member` are the different historical versions of the same user (correct behavior, due to versioning), never two different people.

**Technical note on historical edge cases**: the earliest runs of this feature, predating the introduction of the `original_id_member` field on the register and of automatic participant-snapshot regeneration, may show a `GdprErasureRequest.original_id_member` set to `NULL` - it wasn't yet designed to be saved - while still being consistent. In those cases the snapshot was already clean as a side effect of re-reading the already-anonymized data at the time of a later (re)generation, not through the automatic regeneration function introduced afterward. For every anonymization performed from the current system versions onward, both guarantees are covered directly by the code, not as a side effect.
