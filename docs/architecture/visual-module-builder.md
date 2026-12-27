# Visual Module Builder

Discovery 04. Read [ADR-026](../adr/0026-modular-governed-no-code-architecture.md), [ADR-027](../adr/0027-governed-logical-entity-model.md), [ADR-028](../adr/0028-governed-extensible-field-validation.md), [ADR-029](../adr/0029-hybrid-governed-visual-ui-architecture.md), [ADR-030](../adr/0030-hybrid-governed-expression-rule-architecture.md), [ADR-031](../adr/0031-hybrid-governed-resource-permission-architecture.md), [ADR-032](../adr/0032-hybrid-governed-binding-extension-architecture.md) and [ADR-033](../adr/0033-hybrid-governed-schema-evolution-migration-architecture.md) for the binding conceptual foundation; [Module Engine](module-engine.md) and ADR-013/015–025 remain normative.

## Role and boundaries

Visual Module Builder is an independently activatable first-class business module for visually creating and assembling first-class Declarative Modules. It is an authoring surface, not a second runtime. Deployed definitions use the mandatory Module Engine and shared contracts; disabling authoring or removing author permissions does not itself deactivate or revoke permitted use of published instances, subject to actual dependencies, lifecycle, scope and policy.

The Builder focuses on assembling business modules with data models, views, forms, settings and permitted bindings. Custom Forms focuses on forms/data collection; Automation Engine on governed rules/workflows; Integration Hub on governed external integration. Reuse shared mechanisms/contracts; no competing authorization, data, form, workflow or integration engines. Exact product boundaries, technical ownership and 1.0 feature coverage require separate decisions. Declarative modules execute no arbitrary user code; restricted expressions follow ADR-030; detailed mechanisms remain open. Developer Modules can provide separately governed compatible contracts or contributions.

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

All write paths use authoritative server-side layered validation; UI feedback is not enforcement. Basic computed and conditional values use bounded, side-effect-free declarative evaluation with controlled authorized dependencies and cycle prevention. No arbitrary code or implicit clearing of hidden data. Exact expression contracts, storage, field-level enforcement mechanics and detailed UX remain open (ADR-030/031).

## Hybrid Governed Visual UI Architecture

ADR-029 establishes automatic generation and visual composition of entity-bound forms/views using one shared versioned declarative UI definition and existing platform renderer. Provide Visual Form Builder, Visual View Builder, basic Page Designer, structured responsive layout, drag-and-drop with keyboard alternative and responsive preview. Shared UI Component Registry complements the Module UI Registry and Field Type Registry; provide compatible presentation/editing support for the 23 semantic field types without weakening type constraints. Exact component contracts and external extensions remain open.

Forms and views reference the same governed records by stable identities; multiple purpose-specific forms and views do not duplicate data. The conceptual 1.0 view catalogue is Table, Kanban, Calendar, List, Card/Gallery, Detail and basic Dashboard. Support compatible columns/filters/sort/grouping, form/detail bindings and declared actions where applicable. Named published views are versioned; personal preferences are separate and do not broaden authority. Compose module pages from compatible components and views; trusted shell controls remain platform-owned. Advanced BI and unrestricted pixel positioning are outside the accepted minimum; future scope is open.

Provide conditional visibility/editability and presentation of conditional requirements from governed rules. UI does not replace validation or authorization; no implicit value clearing, arbitrary code or grant of access. Record and action requests, including Kanban movement and aggregates, use server-side authorization, scope, lifecycle, capabilities, validation, integrity and audit. Share compatible component/rendering/binding/validation contracts with Custom Forms, which focuses on data collection rather than whole-module authoring. Precise Custom Forms scope and expression/automation mechanics remain open.

Version UI definitions with the module; validate incompatible/missing bindings and component/view/action declarations, and preview with isolated fictional fixtures. Draft edits never directly change deployed instances. Follow existing publication, package trust, rollout and test governance.

## Hybrid Governed Expression & Rule Architecture

ADR-030 establishes a shared versioned Expression Engine, visual and textual authoring over a common expression model, governed function registry, typed bounded side-effect-free evaluation, authorized contexts and dependencies, cycle detection, safe failure behavior and isolated expression testing. Automation actions remain separately governed; exact language, function signatures, limits and persistence remain open.

## Hybrid Governed Resource & Permission Architecture

ADR-031 establishes a shared logical Resource & Permission Registry and central authorization across module types, stable resource/operation identities, entity/record/field-level controls, custom business permissions, restrictive contextual policies, separated authoring and grant authority, non-granting role templates, protected derived outputs, permission inspection and isolated preview. Exact policy, query enforcement, revocation and migration mechanics remain open.

Permission Designer supports stable resource/operation declarations, scoped policy proposals, role templates and Access Preview. Grant administration and release approval are separate centrally governed authorities; templates never automatically create roles or grant access. Authoring and preview use isolated fictional contexts without live data or impersonation. Effective permission explanations from the central Authorization Engine must redact restricted information.

Current runtime authorization applies to entities, records, fields (independent read/write), forms, views, pages, actions and configuration as applicable. UI visibility, business rules and validation cannot confer access. Restricted Security Policy Profile conditions can narrow an applicable grant only; failure denies access. Custom business actions require separate authorization of underlying operations. Protect computed, aggregate and other derived outputs and contributing protected inputs. Definitions and contract changes follow governed releases and permission impact review; ordinary authorized grant changes remain separate from publication.

## Hybrid Governed Binding & Extension Architecture

ADR-032 establishes visual binding, contract, mapping and extension authoring over existing platform contracts, required/optional provider-instance resolution, governed references, typed mappings and bounded transformations, eligible declarative query/command/event and UI extension contracts, approved integration consumption, basic dependency graph, compatibility review and isolated binding tests. Exact schemas, target resolution, reference/synchronization, failure, adapter and product coverage details remain open.

Separate reusable Binding Declaration from approved Binding Resolution in instance configuration. Discover eligible contracts through existing registries and resolve explicit authorized compatible providers under Configuration Engine and Dependency Engine. Required unresolved/incompatible dependencies prevent activation; optional missing bindings disable affected features only. At runtime fail safely without arbitrary target fallback, recheck current authority, compatibility and state, and preserve independent functionality where possible under existing lifecycle policy.

Allow visual declaration of eligible public queries, commands and events and both host extension points and compatible UI contributions. Support typed map fields/constants/defaults and explicit allowed transformations via ADR-030. Do not automatically expose entities/fields, grant authority through contracts, silently convert incompatible contracts or copy credentials or resolved authority. Authorized governed references are preferred to automatic cross-module copying; protect contributing inputs and outputs under ADR-031. Use approved integration operations through existing adapters and Secrets Manager, not arbitrary HTTP or raw secrets. No duplicate integration or automation engine.

Review version-to-version contract and dependency changes, including changed meaning and capabilities; use existing governed release, approval and recovery processes. Provide protected dependency/binding graph and isolated fixture-based testing. Distinguish validation, activation eligibility and current runtime authorization.

## Hybrid Governed Schema Evolution & Migration Architecture

ADR-033 establishes visual version history/comparison, governed schema and dependency impact analysis, SemVer recommendations, automatic proposals for unambiguous changes and visual typed migration plans, controlled retirement, isolated dry run and authorized instance preflight, independent rollout paths, reversibility/recovery assessment and migration monitoring/history. Exact storage, execution, retention, recovery and technical contracts remain open.

Separate draft revisions, immutable published module versions, logical schema versions, independently versioned public contracts and deployed instance versions. Compare stable identities and semantics, not just labels; distinguish SemVer classification, actual transformation needs, security impact and reversibility. Provide permission-filtered dependency/impact analysis covering models, UI, rules, permissions, configuration and communication/extension bindings. Report known limitations and unresolved mandatory references rather than guessing.

Prepare versioned typed plans visually: deterministic supported changes can receive automatic proposals, ambiguous or destructive changes require explicit decisions. Use bounded authorized expressions to compute values and shared Module/Data Engine mechanisms to execute writes. Retire definitions without implicit physical deletion; purge is separately authorized and governed by retention, dependencies and applicable instance versions. Never discard unmapped records or infer grants from changed schemas.

Separate structural validation, fictional isolated dry run and independently authorized non-mutating instance preflight, with protected results and current-state revalidation. Follow existing ADR-018 version paths, per-instance pins, staged rollout, recovery point, execution and post-migration validation/health gates. Handle interruption, retries and concurrent writes without promising universal downtime-free updates. Classify reversibility and available recovery paths, including compatible definition rollback, safe data recovery, forward recovery and emergency disable. Current policies always apply; no restoration of revoked authority or guarantee of lossless rollback.

Provide permission-filtered monitoring and attributable migration history using existing observability/audit contracts. Exact plan and storage schemas, conversion catalogue, execution/concurrency mechanics, retention/recovery and detailed UI criteria remain open.

## Discovery scope

The conceptual 1.0 authoring, logical entity, field/validation, visual UI, expression, permission, binding/extension and schema evolution/migration foundations are accepted (ADR-026–033). Definition schema, identifier formats/uniqueness, exact system metadata, entity limits, detailed field/relationship/validation mechanisms, reference semantics, form/view/component and personalization contracts, expression/permission enforcement and binding/extension mechanics, collaboration, detailed versioning/migration execution, test and publication UX, integration/automation coverage and detailed 1.0 criteria remain OPEN. See [open decisions](../open-decisions.md). No implementation has started.
