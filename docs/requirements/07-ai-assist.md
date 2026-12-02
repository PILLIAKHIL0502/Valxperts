# 07 AI assistance (`AI`)

AI makes authors and reviewers faster. It never makes a GxP decision, never signs, and never changes a record without a person accepting the change. This positions ValXpert against ValKit AI while staying inside Annex 11 and the draft Annex 22 expectations for AI in GMP.

### AI-001 Governance and controls
Priority: Must · Phase: 5 · Refs: draft EU GMP Annex 22, GAMP 5 AI guidance

Acceptance criteria
- [ ] AI features are off by default; a tenant admin turns them on per feature, and the choice is audited.
- [ ] Customer data is not used to train models; provider agreements with zero data retention where available; the data flow is documented on the trust center.
- [ ] Every AI suggestion is labelled as AI-generated until a person accepts or edits it; acceptance is an audited event that names the person, and the record keeps the provenance ("Drafted with AI, accepted by Priya Shah").
- [ ] AI output is never written straight into an approved or executed version.
- [ ] Model provider and model version used for each suggestion are logged for traceability.
- [ ] A provider adapter (`packages/domain/ai`) keeps the model configurable; Anthropic Claude is the default; tenants in regulated regions can pick a region-pinned endpoint.

### AI-010 Draft requirements and protocols
Priority: Should · Phase: 5

Acceptance criteria
- [ ] From a system description, vendor documents and the tenant's templates, draft a URS, a risk assessment, or test cases with steps and expected results, inserted as a draft for the author to edit.
- [ ] Suggestions reuse the tenant's approved library items before inventing new text, and cite which ones they used.

### AI-011 Review assistant
Priority: Should · Phase: 5

Acceptance criteria
- [ ] Before review, flag: ambiguous or untestable requirements, steps without a measurable expected result, missing evidence requirements on high-risk steps, inconsistent units, and trace gaps.
- [ ] Findings appear as review comments the author resolves (`REC-006`); a reviewer can dismiss them.

### AI-012 Deviation assist
Priority: Could · Phase: 5

Acceptance criteria
- [ ] Suggest category and similar past deviations; draft an impact assessment summary for a person to complete.

### AI-013 Ask the validation file
Priority: Could · Phase: 5

Acceptance criteria
- [ ] Natural-language questions over records the user is allowed to see ("Which OQ tests cover audit trail requirements for LIMS?"), answered with links to the records used; no answer without citations.

### AI-020 AI quality evaluation
Priority: Must · Phase: 5

Acceptance criteria
- [ ] Each AI feature has an evaluation set and a measured acceptance rate; a release that drops quality below the agreed threshold fails CI.
