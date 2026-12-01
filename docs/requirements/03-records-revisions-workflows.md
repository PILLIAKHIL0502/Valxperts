# 03 Records, revisions and workflows (`REC`, `WFL`)

The record engine is the core of ValXpert. Every URS, protocol, execution, deviation and report is a record of some record type, so getting revisions and workflows right here gets them right everywhere.

## Records

### REC-001 Record identity and numbering
Priority: Must · Phase: 1

Acceptance criteria
- [ ] Each record type has a numbering scheme configured with tokens: prefix, site code, project code, year, zero-padded sequence (e.g. `OQ-{SITE}-{YYYY}-{SEQ:4}` → `OQ-HYD-2026-0014`).
- [ ] Numbers are allocated without gaps or duplicates under concurrency (tested with 100 parallel creates).
- [ ] Numbers never change after allocation, including when a record is voided.

### REC-002 Record content model
Priority: Must · Phase: 1

A record version holds typed field values (validated against its record type version), rich-text sections, structured child items (e.g. test cases and steps), attachments and links.

Field types: short text, long text, rich text, number with unit, date, date-time, single and multi select, user, group, yes/no, attachment, record reference, table (repeating rows with typed columns), calculated (formula over other fields), signature placeholder.

Acceptance criteria
- [ ] Server rejects a save that fails the record type's field rules, with a message per field.
- [ ] Rich text is sanitised server-side (allow-list) and stored as structured JSON, not raw HTML.

### REC-003 Versions and revisions
Priority: Must · Phase: 1

- A record starts at version **0.1** in Draft.
- Each saved change in a pre-approval state increments the minor version (0.1 → 0.2).
- Approval (the workflow's "effective" transition) creates the major revision (**1.0**). The approved version is immutable.
- Revising an approved record creates a new draft **1.1** copied from 1.0, while 1.0 stays effective until 2.0 is approved, at which point 1.0 becomes **Superseded**.

Acceptance criteria
- [ ] Only one draft revision may be open per record at a time; starting a second shows who holds the open one.
- [ ] An effective revision cannot be edited by any role, including admins; tests cover API and database level.
- [ ] Superseded and effective revisions remain readable with their own signatures.
- [ ] Records referenced by another record point to a specific revision or to "current effective", chosen by the link type.

### REC-004 Compare revisions
Priority: Must · Phase: 2

Acceptance criteria
- [ ] Side-by-side and inline redline compare between any two versions, covering fields, rich text, tables, test steps and attachments (by hash).
- [ ] Compare is exportable to PDF for change review.

### REC-005 Editing locks and collaboration
Priority: Must · Phase: 1

Acceptance criteria
- [ ] Optimistic concurrency per `ARC-005`; if two users edit the same draft section, the second save gets a merge prompt showing both values.
- [ ] Presence indicators show who is viewing or editing a record.
- [ ] Section-level check-out is available for long documents (configurable per record type).

### REC-006 Comments and review notes
Priority: Must · Phase: 2

Acceptance criteria
- [ ] Reviewers can attach comments to a field, a section or a test step; comments have open/resolved states and are audited.
- [ ] A workflow transition can require all comments to be resolved.
- [ ] Comments are kept with the version they were made on and visible in history.

### REC-007 Links and impact
Priority: Must · Phase: 1

Acceptance criteria
- [ ] Typed links between records (see `ARC-004`) with link rules defined per record type (e.g. "Test case may trace to URS requirement").
- [ ] When a linked record gets a new revision, dependent records show an "Upstream changed" flag with a link to the compare view.
- [ ] A "where used" panel lists every record linking to this one.

### REC-008 Void and retire
Priority: Must · Phase: 1

Acceptance criteria
- [ ] Draft records can be cancelled; effective records can be retired; executions can be voided. Each requires a reason and the signatures the workflow configures.
- [ ] Voided or retired records stay searchable and readable with a clear banner.

### REC-009 Attachments and evidence
Priority: Must · Phase: 1

Acceptance criteria
- [ ] Upload up to 2 GB per file with resumable upload; SHA-256 computed server-side and shown.
- [ ] Inline preview for images, PDF, Office documents (converted preview), video.
- [ ] Malware scan before an attachment becomes available; infected files are quarantined and audited.
- [ ] Attachments on approved or executed versions cannot be removed, only superseded in a new version.

## Workflows

### WFL-001 Workflow definition
Priority: Must · Phase: 1

A workflow is a versioned state machine bound to a record type version:

- **States** with a category: Draft, In review, Approved/Effective, Executing, Completed, Superseded, Retired, Cancelled (categories drive system behaviour; names are configurable).
- **Transitions** with: label shown to users, allowed roles, required fields, required signatures (meaning, count, roles, sequential or parallel), guard conditions, and side effects.
- **Guards**: all comments resolved, all child items in state X, linked records effective, trace coverage complete, required attachments present, custom field condition.
- **Side effects**: create the major revision, supersede the previous revision, notify, create a linked record (e.g. raise a deviation), start a timer.

Acceptance criteria
- [ ] Definitions validate against `packages/config-schema`; invalid workflows cannot be published (unreachable states, no terminal state, a transition with no allowed role).
- [ ] A test suite runs each default workflow end to end.

### WFL-002 Approval routing
Priority: Must · Phase: 1

Acceptance criteria
- [ ] Sequential approvals (QA after System Owner), parallel approvals (all of Engineering, QA, IT), and quorum (any 2 of 3) are supported.
- [ ] Approvers can be fixed users, a role in the record's site or project, a user field on the record (e.g. "System owner"), or a group.
- [ ] A rejection returns the record to a configured state with a mandatory reason and clears signatures collected in that round.

### WFL-003 Workflow versioning for in-flight records
Priority: Must · Phase: 2

Acceptance criteria
- [ ] Publishing a new workflow version does not change records already in flight; they finish on the version they started.
- [ ] An admin can migrate in-flight records to the new version with a state mapping, a reason and a signature; the migration is audited per record.

### WFL-004 Tasks, notifications and SLAs
Priority: Must · Phase: 2

Acceptance criteria
- [ ] Every pending action creates a task in the assignee's "My work" inbox with the record, the action, and the due date.
- [ ] Email and in-app notifications, with a per-user digest option; email links deep-link to the action and never contain record content beyond title and number.
- [ ] SLA timers with reminders and escalation to a configured role.
- [ ] Out-of-office reassigns new tasks to a delegate (see `CMP-016`).

### WFL-005 Bulk actions
Priority: Should · Phase: 3

Acceptance criteria
- [ ] Reviewers can review and sign up to 50 records of the same type and transition in one signing ceremony; each record gets its own signature and audit event.

### WFL-006 Default workflow library
Priority: Must · Phase: 2

Ship these as starting points, editable by tenants:

| Workflow | States |
|---|---|
| Document (URS, FS, DS, plans, reports) | Draft → In review → Approved (effective) → Superseded / Retired |
| Protocol | Draft → Pre-execution review → Approved for execution → Executing → Post-execution review → Completed |
| Execution | Not started → In progress → Executed → Verified → Closed |
| Deviation | Open → Impact assessed → Resolution in progress → Resolution verified → Closed |
| Change control | Requested → Assessed → Approved → Implemented → Verified → Closed |
| Periodic review | Scheduled → In progress → Reviewed → Approved |

Acceptance criteria
- [ ] Each ships with signature meanings, segregation of duties, and guards as described in file 05.
