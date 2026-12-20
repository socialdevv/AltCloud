# Visual Module Builder

Discovery 04. Read [ADR-026](../adr/0026-modular-governed-no-code-architecture.md), [ADR-027](../adr/0027-governed-logical-entity-model.md) and [ADR-028](../adr/0028-governed-extensible-field-validation.md) for the binding conceptual foundation; [Module Engine](module-engine.md) and ADR-013/015–025 remain normative.

## Role and boundaries

Visual Module Builder is an independently activatable first-class business module for visually creating and assembling first-class Declarative Modules. It is an authoring surface, not a second runtime. Deployed definitions use the mandatory Module Engine and shared contracts; disabling authoring or removing author permissions does not itself deactivate or revoke permitted use of published instances, subject to actual dependencies, lifecycle, scope and policy.

The Builder focuses on assembling business modules with data models, views, forms, settings and permitted bindings. Custom Forms focuses on forms/data collection; Automation Engine on governed rules/workflows; Integration Hub on governed external integration. Reuse shared mechanisms/contracts; no competing authorization, data, form, workflow or integration engines. Exact product boundaries, technical ownership and 1.0 feature coverage require separate decisions. Declarative modules execute no arbitrary user code; restricted expressions remain open. Developer Modules can provide separately governed compatible contracts or contributions.

## Definition and authoring flow

Create from scratch, from eligible approved templates, or through authorized duplication of definitions under organization policy and applicable licensing. Definition duplication does not copy business records, permissions, secrets or integration access. Require target-scope validation and appropriate authorization.

Keep draft definition distinct from organization installation/availability and concrete instance. Support declared organization/project scope subject to eligibility/cardinality; editing does not mutate live module schemas or independently versioned instances. Conceptual flow: draft/design, validate, isolated preview/test with fictional fixtures, prepare versioned release, governed review/approval, availability and activation. Preserve ADR-016–019 and ADR-025; validation/testing does not replace trust or authorization; no package code/migration execution during verification.

Separate permissions for authoring, editing, preview/testing, release preparation, review/approval, instance management and ordinary use. Authoring does not grant data access or capabilities; enforce server-side authorization, explicit denies, scope/bindings, lifecycle and central audit. Protect secrets and diagnostic data. No new privileged exception.

## Governed Logical Entity Model & Visual Data Designer

ADR-027 establishes a shared logical entity model independent of forms/views and physical storage. Visual graph and entity inspector author the same definition. A module can declare multiple entities subject to policy; distinguish entity definitions from concrete records stored in a governed instance. Use stable definition and record identity independent of authoring/display names and business identifiers. Platform-derived identity, scope and instance metadata must not be overridden by business field inputs; metadata is not a substitute for central audit.

Keep each instance's business data logically independent under ADR-015/020. Distinguish module-owned entities from governed external references resolved through authorized compatible contracts and bindings with current authorization, capabilities, lifecycle and scope checks. No implicit global entity access, cross-instance sharing or insecure fallback. Forms, views, workflows and services reference the shared model without defining the underlying storage or granting authority. Apply central authorization and audit to all relevant operations.

Model declarations belong to versioned module definitions. Draft edits/preview do not directly modify or delete production data. Validate and assess changes using governed release, migration, rollout and recovery processes; exact storage mapping, detailed field/relationship semantics and migration mechanics remain open.

## Governed Extensible Field & Validation Architecture

ADR-028 establishes a shared versioned Field Type Registry and a conceptual 1.0 catalogue of 23 semantic field types (see ADR for the complete list). Stable field identity is separate from mutable labels. Compatible type contracts cover value semantics, applicable constraints, validation, supported operations and presentation metadata; semantic types need not map one-to-one to physical types.

The logical model supports one-to-one, one-to-many, many-to-many, optional and self-relations, and association entities with business attributes. External references remain governed, not authority grants. Enforce cardinality, integrity and single/composite uniqueness within declared scope, including concurrent writes. Restrict dependent deletion by default; allow detachment only for eligible optional relationships and controlled cascade only under explicit policy, impact assessment, authorization, safeguards and audit.

All write paths use authoritative server-side layered validation; UI feedback is not enforcement. Basic computed and conditional values use bounded, side-effect-free declarative evaluation with controlled authorized dependencies and cycle prevention. No arbitrary code or implicit clearing of hidden data. Advanced expressions, exact contracts, storage, field-level authorization and detailed UX remain open.

## Discovery scope

The conceptual 1.0 authoring, logical entity model and governed field/validation foundations are accepted. Definition schema, identifier formats/uniqueness, exact system metadata, entity limits, detailed field/relationship/validation mechanisms, reference semantics, forms/views, expressions, collaboration, permissions, versioning/migrations, test and publication UX, integration/automation coverage and detailed 1.0 criteria remain OPEN. See [open decisions](../open-decisions.md). No implementation has started.
