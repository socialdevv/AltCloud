# ADR-026: Visual Module Builder — Product Role, Module Creation Model & Boundaries

Status: ACCEPTED
Date: 2026-12-20

## Context

Visual Module Builder is a planned 1.0 business module. AltCloud must enable authorized non-developers to design reusable business modules without creating a second application platform or duplicating governance mechanisms. ADR-013 and ADR-015–025 establish first-class modules, instance scopes, lifecycle, runtime capabilities, versioning, package trust, managed storage, communication, configuration, UI, observability and developer/testing contracts. These remain binding.

## Decision

Adopt Modular Governed No-Code Architecture (Option C), accepted in Discovery 04, question 1.

### Product role and shared contracts

Visual Module Builder is an independently activatable first-class business module for visually authoring full Declarative Modules without requiring arbitrary user code. The resulting modules are governed by the mandatory Module Engine and applicable shared platform contracts, not an independent Builder runtime. Separate authoring and execution: loss of Builder authoring access or disabling its authoring interface does not itself revoke usage or deactivate an otherwise eligible published instance, subject to independently applicable lifecycle, policy and actual dependency restrictions.

The Builder assembles permitted module declarations for business data/entity models, views, forms, configuration, permissions and applicable rule, workflow and integration bindings. Reuse shared mechanisms and contracts rather than implement competing data, form, validation, workflow, integration or authorization engines within the Builder. The Builder focuses on module authoring and assembly; Custom Forms focuses on forms and data collection, Automation Engine on governed business rules and workflows, Integration Hub on governed external integration. These conceptual boundaries do not select precise feature coverage, ownership/deployment topology or technical interfaces for those products. Their scope and language/authoring capabilities require separate discovery.

Declarative Modules contain validated schemas/declarations and must not execute arbitrary user-supplied code (ADR-017). Do not grant direct Core database access, unrestricted network operations, raw secrets or policy bypass. If requirements exceed declarative capabilities, a Developer Module may expose separately governed, compatible public contracts or permitted contributions. A future restricted expression language is not selected by this ADR.

### Authoring model and definitions

Support starting a module from scratch, authorized approved templates, and authorized duplication of an existing definition subject to applicable license and organization policies. Duplication is a new definition and governed authoring operation; it does not automatically copy business data, permissions, secrets, integration bindings or authority. Revalidate compatible contracts, dependency bindings, scope and required grant approvals in the target context. Separate any future data-copy mechanism from definition copying.

Distinguish definition, organization installation/availability and module instance under ADR-015–016. The Builder primarily edits draft module definitions, not the live schema/data of deployed instances. Support organization/project scope declarations subject to definition cardinality, eligibility and organization policies; no declaration creates access or activation authority. Each authorized instance remains logically independent in data, configuration, version and permissions. Do not silently apply draft changes to running instances or override independent version pins.

### Validation, testing and publication

Provide draft design, declaration validation, controlled preview/testing with fictional non-production fixtures, preparation of a versioned declarative release artifact, and governed review/approval, availability and activation. These are conceptual workflow responsibilities rather than final lifecycle states. Distinguish structural validation, observed test results, package integrity/trust, approval and runtime authorization. Follow ADR-016–019/025, including non-executing package verification and separate isolated execution tests where applicable. Publishing and updating require approved version, compatible dependencies, capability review and applicable controlled migration/rollout/recovery. Existing package policies, organization/project boundaries and data retention rules remain binding.

### Authoring authority and security

Separate authority to create/edit definitions, preview/test, prepare releases, review, approve, manage eligible instances and use deployed business operations. Exact permission vocabulary, assignments, authoring scope and collaboration model remain open. Authoring does not confer business-data access, new capabilities, permission to approve one's own release, access to other modules or authority to bypass organization policy. Authorization and capability checks remain server-side, deny by default, respecting explicit denies and current scope/lifecycle. Privileged exceptions remain unresolved. Apply central audit requirements; protect diagnostics and do not disclose secrets.

### Conceptual 1.0 foundation

Target a usable visual authoring workflow for first-class Declarative Modules, with scratch/template/authorized-definition-copy creation, shared governed contracts, draft/published separation, validation and controlled preview/testing, versioned publication and common lifecycle/security. The precise module functionality, data/view/field models, expressions, automation and integration coverage, UX and acceptance criteria remain open for subsequent Discovery 04 questions. No previously accepted 1.0 requirement is removed or postponed.

## Rationale and consequences

Option A (simple data/form builder) offers lower implementation cost but overlaps Custom Forms and limits application authoring. Option B (complete visual application platform) offers broad expressiveness but risks duplicating platform mechanisms and significantly increasing delivery scope. Option C offers full first-class module authoring using governed shared contracts and a coherent authoring experience; it depends on clear interfaces, validation, authoring/production separation and the capabilities of other platform components. No new runtime or technology is mandated.

## Open details

Definition/manifest and template formats, authoring and collaboration scope, exact creation and publication steps, permission catalog, visual data models and storage schemas, field types/relationships, view/form schemas and rendering, restricted expression semantics, binding and extension mechanics, versioning/migration/preview specifics, Builder UI, precise ownership and 1.0 coverage for Custom Forms, Automation Engine and Integration Hub, and measurable 1.0 acceptance criteria remain open. Example modules, roles, controls, release workflows and prototype layouts are illustrative. No stack, arbitrary scripting capability or new privileged exception is approved.

## Proposed verification cases

- An authorized author creates a declarative draft from scratch, an eligible template or an authorized duplicate. Reject unauthorized copying, invalid declarations and incompatible dependencies.
- Copy a definition without copying production records, permissions, raw secrets or integration authority; require target-context revalidation and grants.
- Verify that draft editing, validation and preview do not mutate deployed instances or bypass current policy; tests use isolated fictional fixtures.
- Reject arbitrary user code, direct Core storage access, unauthorized network/secret operations, explicit denies and attempts to self-grant capabilities through declarations.
- Govern release preparation, review/approval, instance activation and updates using existing package, lifecycle and migration requirements; successful validation/tests do not grant approval or runtime authority.
- Verify separately scoped and pinned instances remain independent, and that removing authoring access does not itself remove legitimate runtime access; enforce actual dependency and lifecycle restrictions.
- Test separation of authoring, review, approval, activation and use permissions; apply mandatory audit without secrets.

These are proposed tests, not executed results.
