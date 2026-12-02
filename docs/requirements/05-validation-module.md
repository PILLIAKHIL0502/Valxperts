# 05 Validation module (`VAL`)

The validation lifecycle end to end: what is being validated, why, how it was tested, what went wrong, and the evidence that it is fit for intended use. Built on the record engine (file 03), so every item below is a record type with a default workflow, configurable by the tenant.

```
System / Asset ──▶ Validation project ──▶ Plan
                        │
        URS ──▶ Risk assessment ──▶ FS / DS / Config spec
                        │                  │
                        ▼                  ▼
                 Protocols (IQ / OQ / PQ / CSA tests) ──▶ Executions ──▶ Deviations
                        │                                     │
                        └──────────── Trace matrix ◀──────────┘
                                         │
                                 Summary report ──▶ Released / Validated state
                                         │
                              Periodic review / Change control (file 06)
```

## Systems, assets and projects

### VAL-001 System and asset inventory
Priority: Must · Phase: 3 · Refs: Annex 11 §4.3, GAMP 5

Acceptance criteria
- [ ] Register computerised systems, equipment, instruments, utilities, facilities and processes with: ID, name, type, site, area, owner, GxP impact (yes/no with rationale), GAMP category (1, 3, 4, 5) for software, criticality, supplier, version, and current validation status (Not validated, In validation, Validated, Validated with restrictions, Retired).
- [ ] Validation status is computed from linked projects and reports, not typed by hand.
- [ ] Import from CSV/XLSX with a preview and error report.

### VAL-002 Validation projects
Priority: Must · Phase: 3

Acceptance criteria
- [ ] A project links one or more systems/assets, a team with project-scoped roles, a plan, and its deliverables.
- [ ] A project page shows a deliverables checklist (from the plan or a template) with status, owner and due date, and a progress bar of approved deliverables.

### VAL-003 Validation plan
Priority: Must · Phase: 3

Acceptance criteria
- [ ] Template-driven plan record with scope, approach, deliverables list, acceptance criteria and roles; approving it generates the project's deliverable checklist.

## Requirements and risk

### VAL-010 User requirements (URS)
Priority: Must · Phase: 3

Acceptance criteria
- [ ] Requirements are structured items within a URS record, each with ID (e.g. `URS-0042.R017`), text, category (functional, data integrity, security, regulatory, performance...), GxP critical yes/no, priority, source, and acceptance criteria.
- [ ] Requirement IDs stay stable across URS revisions; deleted requirements show as "Removed in Rev 2.0" in the trace matrix.
- [ ] Bulk import from XLSX/DOCX tables, with mapping preview.

### VAL-011 Specifications
Priority: Must · Phase: 3

Acceptance criteria
- [ ] FS, DS and configuration specification record types with structured items that trace to URS requirements.

### VAL-012 Risk assessment
Priority: Must · Phase: 3 · Refs: ICH Q9(R1), GAMP 5

Acceptance criteria
- [ ] Risk assessment record with configurable method: FMEA (severity × occurrence × detection, RPN) or GAMP-style (impact × probability → priority, then detectability).
- [ ] Each risk links to requirements and to controls/mitigations, and to the tests that verify them.
- [ ] Risk level drives the suggested test approach: high → scripted testing with documented evidence; medium → scripted or unscripted; low → unscripted or exploratory, or vendor leverage (see `VTY-001`).
- [ ] Tenant-configurable scales and matrix colours.

## Protocol authoring

### VAL-020 Protocol structure
Priority: Must · Phase: 3

A protocol (IQ, OQ, PQ, DQ, FAT, SAT, CSA test set, or tenant-defined) contains: header (objective, scope, references, prerequisites, test equipment with calibration due dates, roles), and ordered **test cases**, each with ordered **test steps**.

Each step: instruction, expected result, data capture fields (pass/fail, text, number with unit and acceptance range, date, choice, table, signature, attachment), evidence required (none, optional, required, screenshot), and whether a verifier or witness is required.

Acceptance criteria
- [ ] Authors can add, reorder, duplicate and delete test cases and steps with keyboard and drag and drop.
- [ ] Numeric captures with ranges auto-evaluate pass/fail at execution; the rule is visible to reviewers.
- [ ] Each test case links to the requirements and risks it verifies.

### VAL-021 Pre-execution review
Priority: Must · Phase: 3

Acceptance criteria
- [ ] Protocol workflow requires approval (default: author, reviewer, QA) before any execution can start (`CMP-033`).
- [ ] Reviewers comment on individual steps (`REC-006`).

### VAL-022 Reusable libraries
Priority: Must · Phase: 3

Acceptance criteria
- [ ] Insert approved library test cases and steps into protocols; inserted content records its source library item and version.
- [ ] When the library item is revised, protocols using it show "newer library version available" with a compare; updating is the author's choice, never automatic.

### VAL-023 Protocol revision after approval
Priority: Must · Phase: 3

Acceptance criteria
- [ ] Before execution starts: revising follows `REC-003` (new draft, re-approval).
- [ ] After execution starts: changes require a **protocol amendment** record (reason, impacted steps, approvals). Steps already executed keep their original text and results; amended steps show the amendment reference in the executed record.

## Execution

### VAL-030 Execution workspace
Priority: Must · Phase: 3

A focused, tablet-first screen for executing an approved protocol.

Acceptance criteria
- [ ] Shows one test case at a time with steps, progress, and a sticky action bar; large touch targets (min 44 × 44 px).
- [ ] Executor enters actual results; pass/fail is auto-computed where rules exist and otherwise chosen explicitly; each step is time-stamped and attributed on entry (`CMP-032`).
- [ ] Executor initials each step or each test case (configurable), using signature rules from `CMP-012`.
- [ ] Evidence capture: upload, camera capture on tablets, screenshot paste, and screen capture via browser API; each evidence item gets a reference number shown in the step (e.g. `E-014-07`).
- [ ] Several executors can work on different test cases of one execution at the same time, with presence shown.
- [ ] Executions can be paused and resumed; nothing entered is lost on a dropped connection (autosave per field).
- [ ] Unscripted / exploratory test sessions are supported: a charter, time box, free-form notes and evidence, and a result summary (CSA).

### VAL-031 Corrections during execution
Priority: Must · Phase: 3 · Refs: ALCOA+

Acceptance criteria
- [ ] A recorded actual result can be corrected only through "correct entry", which keeps the original visible (struck through), requires a reason, and is audited (Good Documentation Practice).
- [ ] Late entries are flagged per `CMP-032`.

### VAL-032 Verification and witnessing
Priority: Must · Phase: 3

Acceptance criteria
- [ ] Steps flagged for verification require a second person's signature with meaning "Verified" (segregation per `CMP-015`).
- [ ] Witness signatures can be collected in person on the same device with re-authentication of the witness.

### VAL-033 Offline execution
Priority: Should · Phase: 4

For cleanrooms and plant floors without reliable network.

Acceptance criteria
- [ ] A user checks out an execution to a registered device (PWA); the execution is locked for others while checked out.
- [ ] Data is stored encrypted on the device; entries record device time and are re-stamped with server receipt time on sync; both are kept and shown.
- [ ] Sync resolves cleanly or rejects with a clear reason; no silent overwrite. Signing offline uses a device-held key unlocked by the user's password and is verified on sync.
- [ ] A regulatory justification for the offline timestamp approach is written into the vendor validation pack.

### VAL-040 Deviations and test exceptions
Priority: Must · Phase: 3

Acceptance criteria
- [ ] A failed step offers "Raise deviation" which creates a deviation record pre-linked to the execution, test case and step, with the actual vs expected result copied in.
- [ ] Deviation fields: category, description, impact assessment (on product, data, validation status), root cause, resolution (e.g. protocol error, test error, system defect, documentation), retest required, CAPA reference.
- [ ] Configurable blocking: a deviation can block the remainder of the test case, the protocol, or nothing.
- [ ] Retests are executed as linked re-executions of the affected steps, keeping the original failed result.
- [ ] An execution cannot move to Closed with open deviations unless a QA-approved exception allows it, which is shown in the summary report.

### VAL-041 Post-execution review
Priority: Must · Phase: 3

Acceptance criteria
- [ ] Reviewer sees a review checklist: all steps complete, all evidence present, all deviations resolved or justified, corrections reviewed, audit trail reviewed (`CMP-005`).
- [ ] Executed protocol renders as a PDF/A with every actual result, evidence index, corrections, deviations and signatures.

## Traceability and reporting

### VAL-050 Trace matrix
Priority: Must · Phase: 3

Acceptance criteria
- [ ] Generated live from links: requirement → risk → specification → test case → latest execution result → deviation.
- [ ] Highlights gaps: requirements with no test, GxP-critical requirements tested only unscripted (configurable rule), tests with no requirement, failed or unexecuted tests.
- [ ] Filter by project, system, URS revision, category; export to XLSX and PDF.
- [ ] Coverage gaps can be set as a guard on approving the summary report (`WFL-001`).

### VAL-051 Validation summary report
Priority: Must · Phase: 3

Acceptance criteria
- [ ] Generated from a template, auto-filled with: scope, deliverables and their revisions, executions and results, deviation summary, trace coverage, open items, and a conclusion field for the author.
- [ ] On approval, linked systems move to Validated (or Validated with restrictions) and a periodic review is scheduled (`VTY-030`).

### VAL-052 Validation status dashboard
Priority: Must · Phase: 3

Acceptance criteria
- [ ] Per site: systems by validation status, projects in progress, protocols awaiting approval, executions in progress, open deviations by age, periodic reviews due in 90 days.
- [ ] Every number links to the filtered list behind it.

### VAL-053 Inspection mode
Priority: Should · Phase: 4

Acceptance criteria
- [ ] A time-boxed, read-only inspector account scoped to selected projects or systems, with a request log so the host team sees what the inspector viewed and can prepare front-room/back-room responses.
