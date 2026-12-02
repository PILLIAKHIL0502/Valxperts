# 01 Architecture and tech stack (`ARC`)

## Recommended stack

The stack is chosen so one TypeScript codebase serves both multi-tenant SaaS and single-tenant or customer-cloud deployments, and so Claude Code can work across it with one toolchain.

| Layer | Choice | Why |
|---|---|---|
| Monorepo | pnpm workspaces + Turborepo | Shared types and UI between web, app and api |
| Website | Next.js (existing site, App Router), static where possible, Vercel | Keep what exists, ship fast |
| Platform UI | Next.js App Router + React, Tailwind CSS, Radix UI primitives (shadcn/ui pattern), TanStack Query, React Hook Form + Zod | Accessible primitives, typed forms, mature ecosystem |
| API | NestJS (Node.js LTS) with REST + OpenAPI 3.1, problem+json errors | Modules map to domains; guards and interceptors fit audit and auth |
| Database | PostgreSQL 16+ with row-level security | Transactions, RLS for tenancy, JSONB for configurable fields |
| ORM / migrations | Drizzle ORM + drizzle-kit migrations (SQL reviewed in PR) | Plays well with RLS and raw SQL for triggers |
| Files | S3-compatible object storage with Object Lock (compliance mode) for signed content; MinIO locally | WORM evidence storage |
| Jobs | Redis + BullMQ | PDF rendering, notifications, SLA timers, imports, AI jobs |
| Identity | Keycloak (OIDC/SAML broker) per region; customer SSO federated (Entra ID, Okta, Ping) | Works for SaaS and single-tenant; step-up auth for signing |
| PDF rendering | Headless Chromium (Playwright) render service producing PDF/A-2b | Pixel-accurate executed protocols and reports |
| Search | Postgres full-text search in v1, OpenSearch when needed (`ARC-012`) | Avoid early infrastructure |
| Realtime | Server-sent events for execution presence and notifications | Simpler than websockets behind proxies |
| AI | Provider adapter, Anthropic Claude as default model provider, configurable per tenant, off by default | See file 07 |
| Infra | Docker images, Terraform, AWS (ECS Fargate or EKS), RDS Postgres, ElastiCache, S3, KMS, CloudFront/WAF | AWS confirmed as the cloud (2026-12-02); regions US, EU, India assumed |
| Observability | OpenTelemetry traces and metrics, structured JSON logs, Sentry for errors | No customer data in telemetry |
| CI/CD | GitHub Actions: lint, typecheck, unit, integration, e2e, trace report, SBOM, container scan | Evidence for the vendor validation pack |
| Testing | Vitest (unit, integration against real Postgres via Testcontainers), Playwright (e2e, accessibility with axe) | Tests double as OQ evidence |

## Repository layout (target, after Phase 0)

```
apps/
  web/          # valxperts.com (moved from repo root)
  app/          # platform UI, app.valxperts.com
  api/          # platform API
  renderer/     # PDF render worker
packages/
  db/           # schema, migrations, RLS policies, seed
  domain/       # record engine, workflow engine, signature service, audit service (pure TS + db)
  config-schema/# Zod schemas for record types, fields, workflows, templates, config packages
  ui/           # design system components and brand tokens
  brand/        # logo SVGs, favicons, tokens.css from the logo package
  sdk/          # typed API client generated from OpenAPI
  test-utils/   # factories, requirement tag helpers, trace report generator
infra/          # terraform, docker compose, helm (single-tenant)
docs/
  requirements/ # this folder
  brand/
  adr/          # architecture decision records
```

## Requirements

### ARC-001 Monorepo with the website preserved
Priority: Must · Phase: 0

Convert the repo to a pnpm + Turborepo monorepo and move the existing Next.js site into `apps/web` with no visual or routing change.

Acceptance criteria
- [ ] `pnpm build --filter web` produces the same routes as today: `/`, `/services`, `/industries`, `/approach`, `/why`, `/about`, `/careers`, `/contact`.
- [ ] Vercel deploys `apps/web` with the root directory set accordingly; the README explains it.
- [ ] Git history of the moved files is preserved (`git mv`).

### ARC-002 Local development in one command
Priority: Must · Phase: 0

Acceptance criteria
- [ ] `docker compose up -d` starts Postgres, Redis, MinIO (with Object Lock enabled bucket), Keycloak (with a seeded realm) and Mailpit.
- [ ] `pnpm dev` starts web, app and api; a seeded demo tenant with demo users per role can log in.

### ARC-003 Layered domain architecture
Priority: Must · Phase: 1

The API is split into NestJS modules per domain (identity, tenancy, records, workflow, signatures, audit, files, configuration, validation, reporting, integrations, ai). Domain rules live in `packages/domain` and do not import NestJS.

Acceptance criteria
- [ ] An ESLint boundary rule fails the build if a feature module writes to record tables without the record service.
- [ ] `packages/domain` has no dependency on `@nestjs/*`.

### ARC-004 Core data model
Priority: Must · Phase: 1

Minimum entities (all tenant-owned tables carry `tenant_id`, `created_at`, `created_by`):

- `tenant`, `site`, `user`, `group`, `role`, `permission`, `role_assignment` (scoped to tenant, site or project)
- `record_type`, `record_type_version` (fields, layout, numbering, workflow binding as JSON validated by `config-schema`)
- `workflow`, `workflow_version`
- `record` (stable identity, human number such as `URS-0042`), `record_version` (immutable content snapshot, content hash, minor/major numbers, state)
- `record_link` (typed, directional links: `traces_to`, `mitigates`, `tests`, `raised_from`, `supersedes`)
- `signature` (signer, meaning, timestamp, record_version hash, auth method)
- `audit_event` (append-only, hash-chained)
- `attachment` (object key, SHA-256, size, MIME, Object Lock retention)
- `template`, `library_item` (reusable content)
- validation entities in file 05 (`system_asset`, `project`, `protocol`, `test_case`, `test_step`, `execution`, `step_result`, `deviation`)

Acceptance criteria
- [ ] An ERD is generated into `docs/adr/` from the schema on each migration.
- [ ] Every tenant-owned table has an RLS policy; a CI test enumerates tables and fails if one lacks a policy.

### ARC-005 API contract
Priority: Must · Phase: 1

Acceptance criteria
- [ ] OpenAPI 3.1 is generated from the code and published at `/api/docs` (authenticated) and in the SDK package.
- [ ] Errors use RFC 9457 problem+json with a stable `type` URI.
- [ ] All list endpoints are cursor-paginated and filterable; all mutating endpoints accept an `Idempotency-Key` header.
- [ ] Optimistic concurrency: updates send the version they edited; a stale version returns 409 with the current version.

### ARC-010 Performance budget
Priority: Should · Phase: 3

Acceptance criteria
- [ ] p95 API latency under 300 ms for reads and 600 ms for writes at 200 concurrent users per tenant on the reference environment.
- [ ] A 300-step protocol opens for execution in under 2 seconds on a mid-range tablet over 4G.
- [ ] Trace matrix of 2,000 requirements and 6,000 tests renders in under 3 seconds.

### ARC-011 Availability and recovery
Priority: Must · Phase: 4

Acceptance criteria
- [ ] SaaS target availability 99.9% monthly, published on `status.valxperts.com`.
- [ ] RPO 15 minutes, RTO 4 hours; point-in-time recovery tested quarterly with evidence filed.

### ARC-012 Search
Priority: Should · Phase: 3

Global search across record numbers, titles, fields and attachment text (PDF, DOCX text extraction), respecting permissions.

Acceptance criteria
- [ ] A user never sees a search result for a record they cannot open (tested per role).
- [ ] Results return in under 1 second for a tenant with 100,000 records.

### ARC-020 Architecture decision records
Priority: Should · Phase: 0

Acceptance criteria
- [ ] `docs/adr/` holds one ADR per major choice in the stack table above, so a deviation from this document is recorded rather than silent.
