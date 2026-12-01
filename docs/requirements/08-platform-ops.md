# 08 Tenancy, deployment, security and integrations (`OPS`, `INT`)

## Tenancy and deployment options

ValXpert ships in three ways from one codebase. Customers pick by risk appetite and IT policy; the website explains the options (`WEB-012`).

| Option | Who it's for | How it runs |
|---|---|---|
| **Cloud (multi-tenant SaaS)** | Most customers, fastest start | `app.valxperts.com`, shared infrastructure per region, isolation by RLS and per-tenant encryption keys |
| **Dedicated cloud (single-tenant)** | Large pharma, strict IT policies | Separate database, storage and KMS keys in a ValXperts-managed account, customer chooses region and upgrade window |
| **Customer cloud (bring your own cloud)** | Customers that require deployment in their own AWS or Azure | Helm chart + Terraform modules, ValXperts supports upgrades under a support contract |

### OPS-001 Tenant provisioning
Priority: Must · Phase: 1

Acceptance criteria
- [ ] A ValXperts operator provisions a tenant (name, region, plan, environments, first admin) in one action; the first admin gets an invite.
- [ ] Self-serve trial sign-up from the website creates a Sandbox-only trial tenant with sample data (`WEB-011`), gated by business email verification.

### OPS-002 Isolation
Priority: Must · Phase: 1

Acceptance criteria
- [ ] RLS on all tenant tables (`ARC-004`); a test suite logs in as tenant A and attempts every read and write endpoint against tenant B ids, expecting 404.
- [ ] Per-tenant data encryption keys in KMS for object storage; database encrypted at rest; TLS 1.2+ everywhere.

### OPS-003 Data residency
Priority: Must · Phase: 4

Acceptance criteria
- [ ] Tenants are pinned to a region (US, EU, India at launch); data, backups and logs with customer content stay in that region.

### OPS-004 Release management
Priority: Must · Phase: 4 · Refs: Annex 11 §3, §10

Acceptance criteria
- [ ] Releases are announced at least 14 days ahead with release notes, risk assessment summary and the updated validation pack (`OPS-030`); customers can preview in Sandbox first.
- [ ] Dedicated customers choose their upgrade window.
- [ ] Hotfixes for security issues follow an expedited path that is documented.

### OPS-005 Backup, restore and business continuity
Priority: Must · Phase: 4 · Refs: Annex 11 §16

Acceptance criteria
- [ ] Meets `ARC-011`; restore tests verify audit chain integrity after restore.
- [ ] Business continuity plan published (summary) on the trust center.

### OPS-006 Customer offboarding
Priority: Must · Phase: 4

Acceptance criteria
- [ ] Full export per `CMP-031`; data deletion after contract end with a deletion certificate, unless the customer requests archival hosting.

## Security

### OPS-010 Security program
Priority: Must · Phase: 4

Acceptance criteria
- [ ] OWASP ASVS Level 2 as the application baseline; annual third-party penetration test; findings tracked to closure.
- [ ] SOC 2 Type II readiness by end of Phase 4 and ISO 27001 roadmap; GDPR DPA available.
- [ ] Dependency scanning, SBOM (CycloneDX) per release, container image scanning, secret scanning in CI.
- [ ] WAF and rate limiting on public endpoints; API keys scoped and expiring.

### OPS-011 Operator access
Priority: Must · Phase: 4

Acceptance criteria
- [ ] ValXperts staff have no standing access to customer data; support access needs a time-boxed grant approved by the tenant admin, and every action is in the tenant's audit trail.

## Vendor validation pack

### OPS-030 Vendor validation pack per release
Priority: Must · Phase: 4 · Refs: GAMP 5 (supplier leverage), FDA CSA

What a customer's QA needs to validate ValXpert quickly.

Acceptance criteria
- [ ] For every release: product requirements (this folder, versioned), risk assessment, design overview, the requirement-to-test trace matrix generated from tagged tests (`trace:report`), automated test execution results with CI run links, release notes, known issues, and the supplier quality summary (SDLC, change management, security).
- [ ] An "IQ for SaaS" record per tenant: environment, version, configuration package hash, installed starter packs, generated automatically after each upgrade.
- [ ] A customer OQ starter protocol covering Part 11 controls, pre-loaded in each tenant's validation pack, so the customer's own testing focuses on intended use.
- [ ] Packs are available in-app to tenant admins and QA, signed by ValXperts QA.

## Integrations (`INT`)

### INT-001 Public REST API and webhooks
Priority: Must · Phase: 3

Acceptance criteria
- [ ] Every UI capability that is not a signature is available in the API; signatures through the API require a user-bound token with step-up (`CMP-012`), never a service account.
- [ ] Webhooks for record created, transitioned, signed, deviation raised; signed payloads (HMAC) with retries.

### INT-002 SSO and SCIM
Priority: Must · Phase: 2

Acceptance criteria
- [ ] SAML 2.0 and OIDC SSO with Entra ID, Okta, Ping, Google; SCIM 2.0 user and group provisioning mapped to roles.

### INT-010 Test automation and ALM
Priority: Should · Phase: 4

Acceptance criteria
- [ ] Ingest automated results (`VTY-002`).
- [ ] Two-way sync of requirements and defects with Jira and Azure DevOps (link, not copy, for defects; requirements can be imported into a URS).

### INT-020 QMS and enterprise systems
Priority: Should · Phase: 4

Acceptance criteria
- [ ] Connectors or documented API recipes for Veeva Vault QMS, MasterControl, TrackWise (CAPA, change control, training status); ServiceNow (IT change and CMDB for system inventory); SAP (equipment master for asset inventory).
- [ ] Linked external records show live status in ValXpert.

### INT-030 Document import and export
Priority: Must · Phase: 3

Acceptance criteria
- [ ] Import legacy protocols and URS from DOCX/XLSX into structured records with a mapping preview (AI-assisted parsing is optional per `AI-001`).
- [ ] Export any record to DOCX for customers who need an editable copy for external parties, marked as an uncontrolled copy.
