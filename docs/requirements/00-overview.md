# 00 Overview

## Vision

ValXpert is the validation platform a quality team would choose for itself: paperless, inspection-ready by default, and simple enough that a production supervisor can execute an OQ on a tablet without training beyond a ten-minute walkthrough. Configuration is done by the customer's own validation lead in the browser, with no code and no vendor services ticket.

**One-line pitch:** Plan, author, execute, approve and prove every validation in one Part 11-ready workspace, and configure it yourself in an afternoon.

## Who uses it

| Persona | What they do in ValXpert | What they need most |
|---|---|---|
| Validation lead / CQV engineer | Plans projects, authors protocols from libraries, manages traceability, writes summary reports | Speed of authoring, reusable content, a trace matrix that builds itself |
| Test executor (operator, technician, engineer) | Executes IQ/OQ/PQ steps, captures evidence, raises deviations | A clear step-by-step screen, works on a tablet, offline in a cleanroom |
| QA reviewer / approver | Reviews and e-signs protocols, executions, deviations, reports | Confidence nothing was changed after review, a clean signature flow |
| System owner / process owner | Owns equipment or computerised systems, approves URS and periodic reviews | A status view of what is validated, what is due |
| Tenant administrator | Users, roles, SSO, record types, workflows, templates | No-code configuration with safe promotion from sandbox to production |
| Auditor / inspector (read-only) | Inspects records and audit trails during an inspection | Fast search, readable audit trail, exportable true copies |
| ValXperts consultant | Delivers validation services on the platform for clients | Multi-tenant access with explicit client grant, reusable content packs |

Non-technical users are the default. A feature is not done if a QA reviewer needs a manual to use it.

## Competitive frame

| Product | Strength to match | Gap ValXpert exploits |
|---|---|---|
| Kneat Gx | Paperless execution, reusable libraries, strong traceability, regulated-customer trust | Heavy configuration effort, vendor-led setup, dated authoring UX |
| ValGenesis VLMS | Breadth of validation types (cleaning, process, equipment), asset-centric lifecycle | Complexity, long implementations, cost |
| ValKit AI | AI-assisted CSV and test automation evidence | Narrower scope beyond CSV |
| ALM tools used for validation (Jira + Xray, Polarion, OpenText ALM) | Developer-friendly requirements and test management | Not GxP by default: audit trail, e-signatures and executed-protocol controls need bolt-ons |

**Differentiators to build in, not bolt on:**

1. Self-service, no-code configuration with versioning and sandbox-to-production promotion (`CFG`).
2. A vendor validation pack shipped with every release, so customers leverage supplier testing under GAMP 5 and CSA (`OPS-030`).
3. Risk-based testing built into the protocol model: scripted, unscripted and exploratory testing all first-class (`VAL-030`, `VTY-001`).
4. Evidence ingestion from automated test tools so CSV of modern software does not mean screenshots (`INT-010`).
5. AI assistance that drafts and checks, never signs (`AI`).
6. Plain-language UI and a fast onboarding path, with starter content packs for common validation types (`CFG-040`).

## Scope

**In scope:** everything in files 01 to 10.

**Out of scope for v1** (may come later): full eQMS (CAPA management beyond linking, training management, supplier management, document control for SOPs), LIMS functions, batch records, native mobile apps (the web app is responsive and installable as a PWA instead).

ValXpert links out to an eQMS for CAPA and training records through integrations (`INT-020`).

## Naming

- **ValXperts** is the company and brand, at `valxperts.com`.
- **ValXpert** is the working product name used in these documents. Confirm the final product name before the website's platform pages go live (`WEB-010`).
- Platform URLs: `app.valxperts.com` (SaaS), `docs.valxperts.com`, `trust.valxperts.com`, `status.valxperts.com`.

## Glossary

| Term | Meaning |
|---|---|
| Record | Any controlled item in the platform: a URS, a protocol, an executed test, a deviation, a report |
| Record type | A configurable definition of a kind of record: its fields, layout, numbering, workflow and signatures |
| Revision | A numbered, immutable approved state of a record (e.g. 1.0, 2.0). Drafts between revisions are minor versions (1.1, 1.2) |
| Workflow | The states and transitions a record moves through, with who may act and what signatures are required |
| Protocol | A test document (IQ, OQ, PQ, etc.) containing test cases and steps, approved before execution |
| Execution | A run of an approved protocol, capturing actual results, evidence and signatures |
| Deviation / exception | A recorded discrepancy found during execution, with impact assessment and resolution |
| Trace matrix | The links between requirements, risks, specifications, tests and results |
| Tenant | One customer organisation, isolated from every other |
| Configuration package | An exportable, versioned bundle of record types, workflows and templates |
