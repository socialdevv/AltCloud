# Visual Module Builder

Discovery 04. Read [ADR-026](../adr/0026-modular-governed-no-code-architecture.md) for the binding conceptual foundation; [Module Engine](module-engine.md) and ADR-013/015–025 remain normative.

## Role and boundaries

Visual Module Builder is an independently activatable first-class business module for visually creating and assembling first-class Declarative Modules. It is an authoring surface, not a second runtime. Deployed definitions use the mandatory Module Engine and shared contracts; disabling authoring or removing author permissions does not itself deactivate or revoke permitted use of published instances, subject to actual dependencies, lifecycle, scope and policy.

The Builder focuses on assembling business modules with data models, views, forms, settings and permitted bindings. Custom Forms focuses on forms/data collection; Automation Engine on governed rules/workflows; Integration Hub on governed external integration. Reuse shared mechanisms/contracts; no competing authorization, data, form, workflow or integration engines. Exact product boundaries, technical ownership and 1.0 feature coverage require separate decisions. Declarative modules execute no arbitrary user code; restricted expressions remain open. Developer Modules can provide separately governed compatible contracts or contributions.

## Definition and authoring flow

Create from scratch, from eligible approved templates, or through authorized duplication of definitions under organization policy and applicable licensing. Definition duplication does not copy business records, permissions, secrets or integration access. Require target-scope validation and appropriate authorization.

Keep draft definition distinct from organization installation/availability and concrete instance. Support declared organization/project scope subject to eligibility/cardinality; editing does not mutate live module schemas or independently versioned instances. Conceptual flow: draft/design, validate, isolated preview/test with fictional fixtures, prepare versioned release, governed review/approval, availability and activation. Preserve ADR-016–019 and ADR-025; validation/testing does not replace trust or authorization; no package code/migration execution during verification.

Separate permissions for authoring, editing, preview/testing, release preparation, review/approval, instance management and ordinary use. Authoring does not grant data access or capabilities; enforce server-side authorization, explicit denies, scope/bindings, lifecycle and central audit. Protect secrets and diagnostic data. No new privileged exception.

## Discovery scope

The conceptual 1.0 authoring foundation is accepted. Definition schema, entity model, fields/relationships, forms/views, validation expressions, collaboration, permissions, versioning/migrations, test and publication UX, integration/automation coverage and detailed 1.0 criteria remain OPEN. See [open decisions](../open-decisions.md). No implementation has started.
