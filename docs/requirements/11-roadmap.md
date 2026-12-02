# 11 Roadmap and build plan

Six phases. Each ends with exit criteria that must pass before the next starts. The platform is sellable to early customers at the end of Phase 3 and generally available at the end of Phase 4.

| Phase | Goal | Requirement groups |
|---|---|---|
| 0 Foundation | Monorepo, brand-correct website, dev environment | ARC-001, 002, 020 · UX-001 · WEB-001, 002, 004, 005, 009 |
| 1 Compliance core | Tenancy, identity, record engine, audit trail, e-signatures, base workflows | ARC-003, 004, 005 · CMP-001 to 015, 020, 021, 030, 032, 033 · REC-001, 002, 003, 005, 007, 008, 009 · WFL-001, 002 · OPS-001, 002 · UX-002, 003, 006 |
| 2 Configuration | No-code designers, versioned config, environments, promotion, SSO | CFG-001 to 006, 030, 031, 032 · CMP-016, 040 · REC-004, 006 · WFL-003, 004, 006 · INT-002 · UX-004 |
| 3 Validation MVP | Full validation lifecycle for CSV/CSA and equipment qualification | VAL-001 to 052 (except 033) · VTY-001, 010, 030, 031 · CFG-007, 040, 041 · CMP-022, 023, 031, 041 · INT-001, 030 · ARC-010, 012 · UX-005, 007, 009 · WEB-003, 006, 008, 010 |
| 4 Enterprise and GA | Offline, more validation types, integrations, ops, security, vendor pack | VAL-033, 053 · VTY-002, 003, 011, 020, 021, 032 · OPS-003 to 006, 010, 011, 030 · INT-010, 020 · ARC-011 · UX-008 · WEB-007, 011, 012, 013 |
| 5 AI assist | Governed AI drafting and review | AI-001, 010, 011, 012, 013, 020 · VTY-022 |

## Exit criteria

**Phase 0**
- Site builds from `apps/web`, every route renders, Lighthouse and axe targets in `WEB-009` met, brand review passed against `docs/brand/brand-sheet.png`.
- `docker compose up` + `pnpm dev` works on a clean machine following the README.

**Phase 1**
- A demo user can create a document record, edit it with reasons for change, send it for review, have it approved with two e-signatures, revise it to 2.0, and see the full audit trail and signature manifestations in the UI and the PDF.
- Audit append-only, hash chain, RLS isolation and signature binding tests all green and tagged.
- `trace:report` produces a matrix covering every Phase 1 Must requirement.

**Phase 2**
- A non-technical tester creates a new record type with a custom workflow in Sandbox, exports it as a package, and promotes it to Production, without developer help.
- In-flight records are unaffected by a workflow change (tested).

**Phase 3**
- With the CSV/CSA and equipment packs installed, a team runs a complete validation: system registered → plan → URS → risk → OQ authored from library → approved → executed on a tablet with a failed step, deviation and retest → trace matrix with no gaps → summary report approved → system shows Validated and a periodic review is scheduled.
- Usability study (`UX-009`) passed. Performance budget (`ARC-010`) met.
- External Part 11 / Annex 11 gap assessment by an independent QA consultant shows no critical findings.

**Phase 4**
- Penetration test with no open high or critical findings. SOC 2 Type II observation period started.
- Vendor validation pack generated automatically for the release. Restore test passed.
- First dedicated (single-tenant) deployment running.

**Phase 5**
- AI features pass their evaluation thresholds, governance controls are tested, and the trust center documents AI data use.

## Using these requirements with Claude Code

Start each phase in a fresh Claude Code session at the repo root. `CLAUDE.md` loads automatically. Give it a prompt like the ones below, one requirement group at a time, and review the PR before moving on.

**Phase 0, step 1**
```
Read CLAUDE.md and docs/requirements/01-architecture.md, 09-ui-design-system.md and 10-website.md.
Implement ARC-001 and ARC-002: convert this repo to a pnpm + Turborepo monorepo, move the
existing site into apps/web with git mv, and add docker compose for local services.
Do not change how the site looks. Open a PR listing each acceptance criterion and how you verified it.
```

**Phase 0, step 2**
```
Implement UX-001 and WEB-002: create packages/brand from docs/brand, replace the site's
colour tokens with the brand tokens and accessible shades from 09-ui-design-system.md, and
replace the typed logo with the SVG wordmark. Attach before/after screenshots of every route.
```

**Phase 1 (repeat per group)**
```
Read CLAUDE.md and docs/requirements/02-compliance-foundation.md.
Plan, then implement CMP-001 to CMP-005 (audit trail) in packages/db and packages/domain.
Write tests first, tag each with its requirement ID, and include tests that prove UPDATE and
DELETE on audit_event are rejected. Stop and ask if any acceptance criterion is ambiguous.
```

Suggested Phase 1 order: ARC-003/004/005 → OPS-001/002 (tenancy, RLS) → CMP-020/021 (identity) → CMP-001 to 005 (audit) → REC-001/002/003/005/009 (records) → CMP-010 to 015 (signatures) → WFL-001/002 → REC-007/008 → CMP-030/032/033 → UX-002/003/006 (UI shell).

**Every PR**
- Covers one requirement group, lists the IDs in the title.
- Ticks each acceptance criterion in the description with the test or screenshot that proves it.
- Keeps `trace:report` green: no Must requirement in a finished phase without a tagged test.

## Decisions

Confirmed by Akhil on 2026-12-02:

| Topic | Decision | Requirements affected |
|---|---|---|
| Product name | **ValXpert** (company and brand stay ValXperts); trademark check still to do | `WEB-010` |
| CRM | **Zoho CRM** for website leads, demo requests and quotes | `WEB-005`, `WEB-006` |
| Pricing | **Dynamic**: an estimator driven by a versioned price book, quotes sent to Zoho | `WEB-006` |
| Cloud | **AWS** for SaaS, dedicated and the first customer-cloud target | `ARC` stack, `OPS-003` |

Still assumed, not yet confirmed: launch regions US, EU and India (`OPS-003`). Azure as a second customer-cloud target stays a later option.
