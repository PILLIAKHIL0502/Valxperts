# ValXpert requirements

Requirements for the ValXpert validation platform and the valxperts.com website, written so Claude Code (or any engineer) can build from them one group at a time.

| File | Prefix | What it covers |
|---|---|---|
| [00-overview.md](00-overview.md) | — | Vision, users, competitors, scope, glossary |
| [01-architecture.md](01-architecture.md) | `ARC` | Tech stack, monorepo layout, services, data model |
| [02-compliance-foundation.md](02-compliance-foundation.md) | `CMP` | Part 11 / Annex 11: audit trail, e-signatures, access, retention |
| [03-records-revisions-workflows.md](03-records-revisions-workflows.md) | `REC`, `WFL` | Record engine, revisions, record-type workflows |
| [04-no-code-configuration.md](04-no-code-configuration.md) | `CFG` | Record type designer, form builder, workflow designer, config packages |
| [05-validation-module.md](05-validation-module.md) | `VAL` | Systems and assets, projects, URS, risk, protocols, IQ/OQ/PQ execution, deviations, traceability, reports |
| [06-validation-types.md](06-validation-types.md) | `VTY` | CSV/CSA, equipment, process, cleaning, analytical, periodic review, change control |
| [07-ai-assist.md](07-ai-assist.md) | `AI` | AI drafting, gap analysis, review assist, with human control |
| [08-platform-ops.md](08-platform-ops.md) | `OPS`, `INT` | Tenancy, deployment options, security, integrations, vendor validation pack |
| [09-ui-design-system.md](09-ui-design-system.md) | `UX` | Brand tokens, components, usability for non-technical users |
| [10-website.md](10-website.md) | `WEB` | valxperts.com: rebrand, platform pages, demo funnel, trust center |
| [11-roadmap.md](11-roadmap.md) | — | Phases, exit criteria, and the prompt to give Claude Code for each phase |

## How a requirement is written

```
### CMP-004 Audit trail is append-only
Priority: Must · Phase: 1 · Refs: 21 CFR 11.10(e), Annex 11 §9

The system ...

Acceptance criteria
- [ ] ...
```

- **Priority**: Must (release blocker), Should (planned for the phase, can slip one phase), Could (nice to have).
- **Phase**: see the roadmap. Phase 0 is the foundation; the platform is sellable at the end of Phase 3.
- **Refs**: the regulation or guidance clause the requirement satisfies. These references also seed the platform's own regulatory traceability matrix.

## Regulatory baseline

The platform is designed against: 21 CFR Part 11; EU GMP Annex 11 (current text, and the revised Annex 11 consultation draft plus the new Annex 22 on AI, both to be tracked to final); EU GMP Annex 15 (qualification and validation); ISPE GAMP 5 Second Edition; FDA guidance on Computer Software Assurance; FDA process validation guidance (2011, stages 1 to 3); PIC/S PI 041 data integrity guidance; ALCOA+; WHO TRS data integrity guidance; ISO 13485 and 21 CFR 820 (QMSR) for med-device customers; SOC 2 Type II and ISO 27001 for the SaaS operation.

The platform helps customers comply. It does not make them compliant on its own: each customer still validates its intended use. Requirement `OPS-030` (vendor validation pack) exists to make that work small.
