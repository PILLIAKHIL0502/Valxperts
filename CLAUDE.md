# CLAUDE.md

Guidance for Claude Code working in this repository. Read this first, then the requirement file for whatever you are building.

## What this repo is

Two products under one brand, **ValXperts** (domain `valxperts.com`):

1. **The website** (`apps/web`, today at the repo root). The Next.js 14 marketing site for ValXperts validation services. It will also market the platform.
2. **ValXpert, the platform** (`apps/app` + `apps/api`, not built yet). A multi-tenant cloud validation lifecycle platform for pharma, biotech and med-device companies: paperless IQ/OQ/PQ, CSV/CSA, process, cleaning and equipment validation, with 21 CFR Part 11 / EU Annex 11 controls built in. It competes with Kneat Gx, ValGenesis VLMS, ValKit AI and ALM tools used for validation.

The full requirements live in [`docs/requirements/`](docs/requirements/README.md). Every requirement has an ID such as `CMP-004` or `VAL-021`, a priority, a phase and acceptance criteria.

## How to work in this repo

1. **Build phase by phase.** The order is in [`docs/requirements/11-roadmap.md`](docs/requirements/11-roadmap.md). Do not start a phase until the previous phase's exit criteria pass.
2. **One requirement group per PR.** Name the branch and PR after the IDs it covers, e.g. `feat/CMP-001-006-audit-trail`.
3. **Tag tests with requirement IDs.** Every test that proves an acceptance criterion carries the ID in its title: `it('[CMP-004] rejects UPDATE on audit_event', ...)`. The CI job `trace:report` builds the requirement-to-test matrix from these tags. This matrix becomes part of the platform's own validation pack (see `OPS-030`), so a missing tag is a missing piece of evidence.
4. **Acceptance criteria are the definition of done.** If a criterion cannot be met as written, stop and raise it in the PR description rather than quietly changing behaviour.
5. **Update the docs when behaviour changes.** A change to a requirement needs a change to its file in the same PR, with the reason in the PR body.

## Non-negotiable rules for the platform (GxP)

These hold everywhere in `apps/api`, `apps/app` and `packages/*`. Breaking one is a compliance defect, not a style issue.

- **Never UPDATE or DELETE an audit event.** `audit_event` is append-only, enforced by database grants and a trigger, and hash-chained. Do not add a code path, migration or admin tool that rewrites it.
- **Never hard-delete a GxP record.** Records are retired, superseded or voided with a reason. Physical purge only happens through the retention job (`CMP-030`) after the retention period and a signed purge approval.
- **Every write to a GxP record goes through the record service.** That is the only place that writes the audit event, increments the version and checks workflow state in the same transaction. No direct ORM writes to record tables from feature code.
- **Every e-signature re-authenticates.** Signing requires the password (or SSO step-up) at the time of signing, and stores the signer's printed name, UTC timestamp and meaning, cryptographically bound to the record version hash (`CMP-010` to `CMP-016`).
- **Server time only.** Timestamps come from the database clock (`now()`), stored in UTC. Never trust a client timestamp for an audit event, signature or test result.
- **Tenant isolation is enforced in the database.** Every tenant-owned table has `tenant_id` and a Postgres row-level security policy. Do not bypass RLS with a superuser connection in request paths.
- **Configuration is versioned.** Record types, workflows, templates and form layouts are versioned like records. Records keep the configuration version they were created with.
- **No secrets, PHI or customer data in logs, fixtures or commits.**

## Brand rules (website and platform UI)

From the logo package in [`docs/brand/`](docs/brand/logo-package-README.md):

| Token | Hex | Use |
|---|---|---|
| Deep Ink | `#070B14` | Dark backgrounds, body text on light |
| Signal Blue | `#1F81B7` | Links, primary actions, top of the X gradient |
| Verify Teal | `#199E92` | Charts, secondary accents, foot of the X gradient |
| Pass Green | `#16B082` | Pass / approved / compliant status only. Use sparingly |
| Paper | `#F4F7F7` | Light background, wordmark on dark |

- Use the supplied wordmark and icon files. Never re-type "ValXperts" in a font to fake the logo. (The current `components/Logo.tsx` does this and is scheduled for replacement in `WEB-002`.)
- The X gradient is vertical, Signal Blue on top, Verify Teal at the foot. Never recolour, rotate, stretch, outline or add glow.
- Clear space around the logo equals the height of the X. Minimum width 120px for the wordmark, 24px for the icon.
- Pass Green is a status colour. Do not use it for generic buttons in the platform, because users must be able to trust that green means "passed".

## Commands

Today (website only, repo root):

```bash
npm install
npm run dev      # http://localhost:3000
npm run build
npm run lint
```

After Phase 0 (`WEB-001`, `ARC-001`) the repo becomes a pnpm + Turborepo monorepo:

```bash
pnpm install
pnpm dev --filter web        # marketing site
pnpm dev --filter app        # platform UI
pnpm dev --filter api        # platform API
pnpm db:migrate              # apply migrations (packages/db)
pnpm test                    # unit + integration (Vitest)
pnpm e2e                     # Playwright, pass --trace off unless debugging
pnpm trace:report            # requirement-to-test matrix
docker compose up -d         # Postgres, Redis, MinIO, Keycloak, Mailpit
```

Keep this section accurate when scripts change.

## Code conventions

- TypeScript strict everywhere. No `any`. Validate every boundary (HTTP, queue, file import) with Zod; derive types from schemas.
- Named exports. Small functions. Errors are thrown typed exceptions, mapped to HTTP problem+json at the API edge.
- UI text is plain language for non-technical users: "Send for approval", not "Transition to IN_REVIEW". Every destructive or signing action explains its consequence before the user confirms.
- Accessibility: WCAG 2.2 AA for both the website and the platform.
- Dates shown to users carry their time zone, e.g. `02 Dec 2026 14:05 IST`.
