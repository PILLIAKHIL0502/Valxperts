# 04 No-code configuration (`CFG`)

The promise: a validation lead configures ValXpert to match their SOPs in the browser, safely, without a vendor services project. This is the biggest gap in the incumbents and the main reason to switch.

Design rule for every screen in this file: a tenant admin with no technical background should finish the task without documentation. Each designer has a live preview, plain-language validation messages, and undo before publish.

### CFG-001 Record type designer
Priority: Must · Phase: 2

Acceptance criteria
- [ ] Create a record type from scratch or by copying a shipped one: name, plural name, icon, numbering scheme (`REC-001`), retention (`CMP-030`), allowed link types (`REC-007`), and bound workflow.
- [ ] Add, reorder, group and remove fields of the types in `REC-002` with drag and drop; set label, help text, required (always or from a state onward), default, validation rule, visibility condition, and who may edit per state.
- [ ] Removing a field from a new version hides it from new records but keeps data on existing records (no data loss is possible through the designer).
- [ ] Changes are saved as a draft record type version and only take effect when published (`CFG-030`).

### CFG-002 Form layout builder
Priority: Must · Phase: 2

Acceptance criteria
- [ ] Arrange fields into sections, tabs and two-column rows; preview desktop and tablet widths live.
- [ ] Separate layouts can be configured for create, edit, review and print/PDF.
- [ ] Layout changes never alter stored data.

### CFG-003 Workflow designer
Priority: Must · Phase: 2

A visual editor for `WFL-001` definitions.

Acceptance criteria
- [ ] States as nodes, transitions as arrows; side panel to set roles, signatures, guards and side effects in plain language ("Before this step, all review comments must be resolved").
- [ ] Inline validation blocks publish for unreachable states, dead ends, or transitions nobody can perform, and explains each problem.
- [ ] "Simulate" mode walks a dummy record through the workflow as different roles and shows which buttons each role would see.

### CFG-004 Template and content library designer
Priority: Must · Phase: 2

Acceptance criteria
- [ ] Admins create document templates (URS, protocol, report) with fixed sections, guidance text, and placeholders that pull from fields (e.g. `{{system.name}}`).
- [ ] Reusable library items (test cases, test steps, requirement sets, risk scenarios) are records themselves, versioned and approved, and can be inserted into protocols (`VAL-022`).

### CFG-005 Roles and permissions designer
Priority: Must · Phase: 2

Acceptance criteria
- [ ] A permission matrix screen (roles × record types × actions) with sensible defaults: Viewer, Author, Executor, Reviewer, Approver, QA Approver, System Owner, Admin, Auditor (read-only including audit trail).
- [ ] A "check access" tool answers "Why can't Priya approve OQ-014?" with the exact missing role or guard.

### CFG-006 Picklists, units and reference data
Priority: Must · Phase: 2

Acceptance criteria
- [ ] Tenant-managed lists (sites, departments, reasons for change, deviation categories, risk scales, units of measure) with versioning; retired values stay on historic records.

### CFG-007 Dashboards and saved views
Priority: Should · Phase: 3

Acceptance criteria
- [ ] Users save filtered list views and share them with a role.
- [ ] Admins build dashboards from widgets (counts, status by project, overdue tasks, deviations by category, validation status by system) without code.

## Safe change and promotion

### CFG-030 Configuration versions and publish
Priority: Must · Phase: 2 · Refs: Annex 11 §10

Acceptance criteria
- [ ] Every configuration object has draft and published versions with a diff view.
- [ ] Publishing requires a reason; with "controlled configuration" turned on, it also requires an approved configuration change record linked to the publish (`CMP-040`).
- [ ] Records always store the configuration version they were created under and render with it.

### CFG-031 Environments: sandbox, validation, production
Priority: Must · Phase: 2

Acceptance criteria
- [ ] Each tenant gets at least a Sandbox and a Production environment, with an optional Validation (UAT) environment, fully isolated in data.
- [ ] Sandbox can be refreshed from Production configuration (never data unless explicitly requested and anonymised).

### CFG-032 Configuration packages
Priority: Must · Phase: 2

Acceptance criteria
- [ ] Export selected configuration (record types, workflows, templates, roles, picklists, library items) as a signed, versioned package (JSON + manifest with hashes).
- [ ] Import into another environment shows a dependency check and a human-readable diff before applying; apply is one transaction and fully audited.
- [ ] Packages are the only way configuration moves into Production when the tenant turns on "promotion only" mode.
- [ ] An auto-generated configuration specification (PDF) describes the published configuration for the tenant's validation file.

### CFG-040 Starter content packs
Priority: Must · Phase: 3

Shipped, GAMP 5-aligned packs a tenant can install in one click, then adapt:

- **CSV / CSA pack**: URS, functional risk assessment, validation plan, IQ/OQ/PQ (or CSA scripted/unscripted test) templates, trace matrix, validation summary report.
- **Equipment and facility qualification pack**: DQ, IQ, OQ, PQ templates; utilities (HVAC, purified water, compressed air) test libraries.
- **Process validation pack**: Stage 1 to 3 documents and CPV plan.
- **Cleaning validation pack**: MACO calculation sheet, sampling plan, protocol and report.
- **Analytical method validation pack**: ICH Q2(R2) parameter templates.
- **Spreadsheet validation pack**.

Acceptance criteria
- [ ] Installing a pack into a fresh tenant gives a working end-to-end flow (author → approve → execute → report) with no further configuration.
- [ ] Packs are versioned; updates show a diff and never overwrite tenant changes silently.

### CFG-041 Guided onboarding
Priority: Should · Phase: 3

Acceptance criteria
- [ ] A setup wizard for new tenants: company and sites, SSO or local users, choose packs, invite team, run a sample protocol. Completed in under 30 minutes in usability testing with a non-technical QA user.
