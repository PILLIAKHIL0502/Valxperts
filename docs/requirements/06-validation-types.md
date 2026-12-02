# 06 Validation types and lifecycle (`VTY`)

Specialised behaviour on top of the generic validation module, so each validation discipline feels purpose-built. Each type ships as a starter content pack (`CFG-040`) plus the specific features below.

## Computer system validation and CSA

### VTY-001 Risk-based CSV / CSA approach
Priority: Must · Phase: 3 · Refs: GAMP 5 2nd ed., FDA CSA guidance

Acceptance criteria
- [ ] Per requirement, the test approach (vendor leverage, unscripted, exploratory, scripted, automated) is chosen from the risk outcome and recorded with rationale.
- [ ] Vendor-leveraged requirements link to the supplier's evidence (document or URL with hash) instead of a test case.
- [ ] Records the intended use and GAMP category, and scales required deliverables by category (e.g. Cat 3 skips DS).

### VTY-002 Automated test evidence
Priority: Should · Phase: 4

Acceptance criteria
- [ ] Results from automated test tools (JUnit XML, Playwright/Cypress JSON, Tricentis, Selenium) post to the API (`INT-010`), map to test cases by key, and are stored with logs and artifacts as evidence for an execution, with the pipeline run URL and commit SHA.
- [ ] A reviewer signs the automated execution like a manual one.

### VTY-003 Spreadsheet and small-system validation
Priority: Could · Phase: 4

Acceptance criteria
- [ ] Lightweight template: intended use, formula verification table, cell protection checks, version and hash of the validated file.

## Equipment, facilities and utilities

### VTY-010 Equipment qualification (DQ/IQ/OQ/PQ, FAT/SAT)
Priority: Must · Phase: 3 · Refs: EU GMP Annex 15

Acceptance criteria
- [ ] Protocol types for DQ, FAT, SAT, IQ, OQ, PQ with test libraries for common checks (documentation, utilities connection, calibration status, alarms, interlocks, power failure recovery).
- [ ] FAT/SAT results can be leveraged into IQ/OQ with a justification link.
- [ ] Test instruments used in execution are recorded with ID and calibration due date; execution warns if a calibration is past due on the execution date.

### VTY-011 Calibration and requalification schedule
Priority: Should · Phase: 4

Acceptance criteria
- [ ] Assets carry requalification intervals; due items appear on the dashboard and create tasks 60 days ahead.

## Process validation

### VTY-020 Process validation lifecycle
Priority: Should · Phase: 4 · Refs: FDA PV guidance 2011, EU Annex 15

Acceptance criteria
- [ ] Stage 1 (process design: CQAs, CPPs, control strategy), Stage 2 (PPQ protocol and report with batch results tables), Stage 3 (CPV plan).
- [ ] PPQ batch result tables compute mean, SD, min, max and Cpk against specification limits, with the formula shown.

## Cleaning validation

### VTY-021 Cleaning validation
Priority: Should · Phase: 4 · Refs: EU Annex 15, EMA HBEL guideline

Acceptance criteria
- [ ] Product and equipment matrix with shared surface areas; worst-case product selection with recorded rationale.
- [ ] MACO calculation using HBEL/PDE as the default basis, with optional legacy criteria (1/1000 dose, 10 ppm) shown for comparison; all inputs, formulas and results visible and versioned.
- [ ] Sampling plan (swab/rinse locations, recovery factors) feeds protocol steps with acceptance limits computed from MACO.
- [ ] A change in any input (new product, new PDE) flags affected cleaning validations as "needs reassessment".

## Analytical

### VTY-022 Analytical method validation
Priority: Could · Phase: 5 · Refs: ICH Q2(R2)

Acceptance criteria
- [ ] Parameter templates (specificity, linearity, range, accuracy, precision, LOD/LOQ, robustness) with result tables and acceptance criteria.

## Lifecycle after go-live

### VTY-030 Periodic review
Priority: Must · Phase: 3 · Refs: Annex 11 §11

Acceptance criteria
- [ ] Interval set per system by criticality (e.g. 1, 2, 3 years); reviews auto-created and assigned to the system owner ahead of due date.
- [ ] Review template pulls in: changes since last review, deviations, incidents, audit trail review status, user access review (`CMP-022`), open CAPAs (via `INT-020`); outcome is "remains validated", "remains validated with actions" or "requires revalidation".

### VTY-031 Change control
Priority: Must · Phase: 3 · Refs: Annex 11 §10, Annex 15 §11

Acceptance criteria
- [ ] Change request record with impact assessment on validated state: affected systems, requirements, specs and tests are proposed from the trace links.
- [ ] Approval generates the revalidation tasks (new protocol, regression test set from linked tests).
- [ ] Systems under an open approved change show "Change in progress".
- [ ] Tenants that already run change control in an eQMS link to it instead (`INT-020`).

### VTY-032 Retirement and decommissioning
Priority: Should · Phase: 4

Acceptance criteria
- [ ] Decommissioning plan and report record types, including data migration and archival verification, which move the system to Retired.
