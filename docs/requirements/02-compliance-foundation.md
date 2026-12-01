# 02 Compliance foundation (`CMP`)

Part 11 and Annex 11 controls that every module relies on. Build these first in Phase 1; nothing GxP ships without them.

## Audit trail

### CMP-001 Every GxP change is audited
Priority: Must · Phase: 1 · Refs: 21 CFR 11.10(e), Annex 11 §9, PIC/S PI 041

Every create, modify, state change, signature, link, attachment, void, export and configuration change on a GxP record writes an `audit_event` in the same database transaction as the change.

Each event stores: event id, tenant, record id and version, action, field-level before and after values, user id and printed name at the time, role used, UTC server timestamp, reason for change (when required), client IP, user agent, correlation id, and the previous event's hash.

Acceptance criteria
- [ ] A test changes each field type on a record and asserts one audit event per change with correct before and after values.
- [ ] If the audit insert fails, the business change rolls back (tested by forcing an insert failure).
- [ ] Previous values are never obscured: the full history of a field can be reconstructed from audit events alone.

### CMP-002 Reason for change
Priority: Must · Phase: 1 · Refs: Annex 11 §9

Changes to a record after it has left Draft (and any configuration change) require a reason. Tenants configure a pick list of reasons plus free text.

Acceptance criteria
- [ ] The save button stays disabled until a reason is given, when one is required.
- [ ] The reason appears in the audit trail viewer next to the change.

### CMP-003 System-only timestamps
Priority: Must · Phase: 1 · Refs: 21 CFR 11.10(e)

Acceptance criteria
- [ ] Audit, signature and execution timestamps come from the database clock; any client-sent timestamp field is ignored and a test proves it.
- [ ] Hosts use NTP; a health check alerts if clock skew exceeds 1 second.
- [ ] UI shows times in the user's time zone with the zone label; exports show UTC and the user's zone.

### CMP-004 Audit trail is append-only and tamper-evident
Priority: Must · Phase: 1 · Refs: 21 CFR 11.10(e), Annex 11 §9

Acceptance criteria
- [ ] The application database role has INSERT and SELECT only on `audit_event`; a trigger raises on UPDATE, DELETE and TRUNCATE. Tests prove each is rejected.
- [ ] Each event stores `hash = SHA-256(prev_hash || canonical_json(event))` per tenant chain.
- [ ] A nightly job verifies every tenant chain and raises a critical alert on a break; the result is itself audited.
- [ ] A daily chain head per tenant is written to Object Lock storage as an external anchor.

### CMP-005 Audit trail review
Priority: Must · Phase: 1 · Refs: Annex 11 §9, PIC/S PI 041

Readable audit trail on every record, plus a tenant-wide audit search.

Acceptance criteria
- [ ] Record audit trail shows who, what (field label, old value, new value), when, why, in plain language: "Priya Shah changed Expected result from 'Green light' to 'Green LED lit' on 02 Dec 2026 14:05 IST. Reason: Typo correction."
- [ ] Filter by user, date range, action, record type; export to PDF and CSV with a generated-by footer.
- [ ] An "Audit trail reviewed" action lets QA sign that they reviewed a record's audit trail; workflows can require it before approval.

## Electronic signatures

### CMP-010 Signature manifestation
Priority: Must · Phase: 1 · Refs: 21 CFR 11.50

Every signature shows the signer's printed name, the UTC date and time (with local display), and the meaning (Authored, Reviewed, Approved, Executed, Verified, Witnessed, or a tenant-defined meaning). The manifestation appears on screen, in every PDF and in every export.

Acceptance criteria
- [ ] Rendered PDF of a signed record includes a signature block with all three elements per signature.

### CMP-011 Signature binding to the record
Priority: Must · Phase: 1 · Refs: 21 CFR 11.70

A signature stores the SHA-256 hash of the exact record version content it signed. It cannot be copied, moved or reused.

Acceptance criteria
- [ ] Changing any content after signing creates a new version, and the UI marks prior signatures as applying to the earlier version only.
- [ ] A verification endpoint recomputes the hash and reports "Signature valid for version 2.0".

### CMP-012 Re-authentication at signing
Priority: Must · Phase: 1 · Refs: 21 CFR 11.200(a)

Acceptance criteria
- [ ] Signing requires the user's ID and password in the signing dialog. Within one continuous session, the first signature requires both components and later signatures require at least the password, configurable by the tenant to always require both.
- [ ] SSO tenants sign with an OIDC step-up (`prompt=login`, `max_age=0`) and the IdP auth time is recorded; signing fails if the IdP auth is older than 60 seconds.
- [ ] Five failed signing attempts lock signing for the user and notify the tenant security contact (11.300(d)).

### CMP-013 Signature intent and consequence
Priority: Must · Phase: 1

Acceptance criteria
- [ ] The signing dialog states, in plain language, what is being signed, the meaning, and what happens next ("Approving will make OQ-014 Rev 2.0 effective and lock it for execution").
- [ ] The signer must tick a statement of intent configured by the tenant (default: "I understand this electronic signature is the legally binding equivalent of my handwritten signature").

### CMP-014 Signature certification record
Priority: Must · Phase: 1 · Refs: 21 CFR 11.100(c)

Acceptance criteria
- [ ] Before a user's first signature, they accept a signature certification statement; acceptance is stored and exportable per user so the tenant can file its letter of certification with FDA.

### CMP-015 Segregation of duties in signing
Priority: Must · Phase: 1

Acceptance criteria
- [ ] Workflow rules can forbid the same person signing two meanings on one version (e.g. author cannot approve); the default templates turn this on.
- [ ] Executor and verifier of the same step must be different people unless the step is configured otherwise, and the exception is audited.

### CMP-016 Signature delegation
Priority: Should · Phase: 2

Acceptance criteria
- [ ] A user can delegate signing authority for a date range to a user holding the same role; the signature manifestation shows "signed by X on behalf of Y".

## Access control and identity

### CMP-020 Unique accounts and role-based access
Priority: Must · Phase: 1 · Refs: 21 CFR 11.10(d)(g), 11.100(a), 11.300(a)

Acceptance criteria
- [ ] Usernames are unique per tenant and are never reused, even after deactivation.
- [ ] Permissions are granted through roles scoped to tenant, site or project; there are no per-user ad hoc permissions.
- [ ] Every API endpoint declares a required permission; a CI test fails if an endpoint has none.

### CMP-021 Password and session policy
Priority: Must · Phase: 1 · Refs: 21 CFR 11.300(b), Annex 11 §12

Acceptance criteria
- [ ] Tenant-configurable password length (min 12 default), breached-password check, history, expiry (off by default in line with NIST 800-63B, available for tenants whose SOPs require it).
- [ ] MFA available for local accounts (TOTP, WebAuthn); can be enforced per tenant.
- [ ] Idle session timeout configurable (default 15 minutes) with a warning at 1 minute.
- [ ] Account lockout after configurable failed attempts, with an audited unlock.

### CMP-022 Access review
Priority: Should · Phase: 3 · Refs: Annex 11 §12

Acceptance criteria
- [ ] A periodic user access review report lists users, roles, last login, and is signed off in the platform.

### CMP-023 Training gate
Priority: Should · Phase: 3 · Refs: 21 CFR 11.10(i)

Acceptance criteria
- [ ] A role can require a training attestation (internal record or synced from an eQMS/LMS via `INT-020`) before it is effective for the user; ungated users see why an action is unavailable.

## Records, copies and retention

### CMP-030 Retention and legal hold
Priority: Must · Phase: 1 · Refs: 21 CFR 11.10(c), Annex 11 §17

Acceptance criteria
- [ ] Retention period configurable per record type (default 15 years after retirement); attachments for signed versions sit in Object Lock compliance mode until retention end.
- [ ] Legal hold blocks purge for a record or project.
- [ ] Purge after retention requires a signed approval and leaves a tombstone audit event.

### CMP-031 Accurate and complete copies
Priority: Must · Phase: 3 · Refs: 21 CFR 11.10(b), Annex 11 §8

Acceptance criteria
- [ ] Any record exports as PDF/A (human-readable, with signatures, audit trail appendix optional) and as JSON plus attachments (electronic), with a manifest of SHA-256 hashes.
- [ ] A "certified true copy" export adds a signed statement by the exporting user.
- [ ] A full tenant export (all records, audit trail, attachments, configuration) is available to tenant admins for exit or archival.

### CMP-032 Data integrity controls (ALCOA+)
Priority: Must · Phase: 1

Acceptance criteria
- [ ] Attributable: every value carries its author through the audit trail.
- [ ] Contemporaneous: execution results are time-stamped at entry; late entries are flagged "late entry" with a mandatory reason.
- [ ] Original: uploaded evidence keeps its original file and hash; previews are derived copies.
- [ ] Accurate: field-level validation rules (ranges, formats, required) enforced server-side.
- [ ] Complete, consistent, enduring, available: covered by CMP-001, CMP-004, CMP-030, CMP-031.

### CMP-033 Operational and device checks
Priority: Must · Phase: 1 · Refs: 21 CFR 11.10(f)(h)

Acceptance criteria
- [ ] The workflow engine enforces step sequence (e.g. no execution before protocol approval; no step N+1 before step N when sequential).
- [ ] Executions record device/session identifiers; a tenant can restrict execution of specified protocols to registered devices.

## Configuration control of the platform itself

### CMP-040 Configuration changes are controlled
Priority: Must · Phase: 2 · Refs: Annex 11 §10, GAMP 5

Acceptance criteria
- [ ] Changes to record types, workflows, templates, roles and tenant settings are versioned, audited and (when the tenant turns on "controlled configuration") require an approved configuration change record before activation. See `CFG-030`.

### CMP-041 Incident and security event log
Priority: Should · Phase: 3 · Refs: Annex 11 §13

Acceptance criteria
- [ ] Security events (failed logins, lockouts, permission changes, exports, API key use) are logged per tenant and visible to tenant security admins.
