# Open decisions register

| Topic | Status |
|---|---|
| Project license | ACCEPTED — Apache-2.0 (ADR-014) |
| Contribution governance, branding and third-party notices | OPEN |
| Final stack and repository layout | OPEN |
| Kubernetes release scope | OPEN |
| Owner access in restricted projects and break-glass | OPEN |
| Role catalog, hierarchy, skills and project groups | OPEN / partially accepted |
| Delegation without operational access and revocation | OPEN |
| Resource inheritance and move semantics | OPEN |
| Audit retention, integrity, delivery and failure behavior | OPEN |
| Identity provider precedence and SCIM profile | OPEN |
| Authentication defaults and recovery | OPEN |
| Concrete runtime, SDK, isolation and migration mechanics | OPEN |
| Manifest schema, per-module cardinality, exact lifecycle transitions and policy composition | OPEN |
| Package and trust model | ACCEPTED — policy-based (ADR-019) |
| Concrete package format, signing, key management, SBOM, revocation response, dependency resolution, rollout gates and recovery mechanics | OPEN |
| Module data ownership, isolation and storage contracts | ACCEPTED — hybrid governed storage (ADR-020) |
| Physical storage isolation, schema format, file storage, cross-module transactions, sharing rules and backup formats | OPEN |
| Module communication and event contracts | ACCEPTED — hybrid governed communication (ADR-021) |
| Concrete communication protocols, broker, event schemas, ordering, delivery guarantees per class, retention, replay, retries, version adapters, consistency and cross-module transactions | OPEN |
| Module configuration, settings and secrets governance | ACCEPTED — policy-governed hierarchy and central secrets management (ADR-022) |
| Configuration schema, merge and policy composition, conflict handling, apply modes, revision retention, concurrency and detailed migration/approval mechanics | OPEN |
| Secrets storage, encryption, key management, protected backup/recovery, privileged access, rotation automation and external provider selection/1.0 coverage | OPEN |
| Module UI integration, navigation and extension points | ACCEPTED — hybrid governed UI architecture (ADR-023) |
| Frontend stack, isolation, bridge/SDK, declarative UI schema and manifest, route format, extension contract schema and composition, lifecycle/view refresh and caching, design system, accessibility, localization and detailed shell surfaces | OPEN |
| Module observability, diagnostics and operational health | ACCEPTED — hybrid governed observability (ADR-024) |
| Telemetry contracts/backends, instrumentation and attribution, health states and gates, retention/sampling, quotas, alert/incident policies, external integrations, support bundle mechanics, recovery and operational UI | OPEN |
| Module Developer Experience, SDK & Testing Contracts | ACCEPTED — hybrid governed developer experience and SDK architecture (ADR-025); conceptual 1.0 tooling baseline |
| SDK language(s), API/package layout, CLI, local development/runtime isolation, test frameworks and fixtures, compatibility/support/deprecation policies, report schemas, CI integration, required release gates and evidence | OPEN |
| Discovery 03 remaining-decision review and phase completion | ACCEPTED — Controlled Discovery Closure (conceptual only, 2026-12-20); see [Final Review](discovery/module-engine-final-review.md) |
| Discovery 04 start and first topic | ACCEPTED — ADR-026, modular governed no-code architecture |
| Visual Module Builder role, creation model and boundaries | ACCEPTED — ADR-026 |
| Definition and template schemas, collaboration and authoring scope, exact authoring/permission/publication workflow, expression limits, binding/extension mechanics and detailed 1.0 feature/acceptance criteria | OPEN |
| Visual Data Model & Entity Designer | ACCEPTED — governed logical entity model and visual data designer (ADR-027) |
| Entity/record identifier formats, uniqueness, namespace and business identifiers, exact metadata, model schema/limits, external reference semantics, physical mapping, model evolution and detailed designer UX | OPEN |
| Fields, Relationships & Validation | ACCEPTED — governed extensible field and validation architecture (ADR-028); conceptual 1.0 semantic catalogue |
| Field identifiers, type/value/constraint schemas, precision and representation, registry extension mechanisms and 1.0 provider scope, relationship/reference and deletion/recovery details, uniqueness concurrency mechanisms, validation diagnostics, expression/evaluation semantics, detailed field-level authorization mechanisms and physical mapping | OPEN |
| Visual Form & View Builder | ACCEPTED — hybrid governed visual UI architecture (ADR-029); conceptual 1.0 generated/customized forms and views, seven view types, shared UI components, page composition and declarative actions |
| UI definition and component schema, registry/extension/provider mechanics, per-view and action/query binding contracts, layout/responsive rules, personalization persistence/sharing, conditional UI diagnostics, detailed Custom Forms scope and measurable UX criteria | OPEN |
| Declarative Expressions & Business Rules | ACCEPTED — ADR-030; hybrid governed expression and rule architecture |
| Expression language, function contracts, limits, evaluation, persistence, extension and detailed error semantics | OPEN |
| Permissions & Resource Governance | ACCEPTED — ADR-031; hybrid governed resource and permission architecture, including conceptual 1.0 entity/record/field-level authorization |
| Resource/operation identifiers, registry schema, inheritance/moves, policy profile syntax/limits, authoritative context and team hierarchy, field operation applicability, policy/query enforcement, derived data protection, revocation/cache/propagation, permission diagnostics and migration details | OPEN |
| Module Bindings, Integrations & Extension Contracts | ACCEPTED — ADR-032; hybrid governed binding and extension architecture, conceptual 1.0 visual authoring and contract use/provision |
| Binding/contract/mapping schemas, exact target-resolution and change mechanics, compatible transformations/adapters, reference/copy/synchronization and revocation semantics, partial availability, event and UI extension details, integration/automation coverage and binding test/UI criteria | OPEN |
| Module Versioning, Schema Evolution & Migrations | ACCEPTED — ADR-033; hybrid governed schema evolution and migration architecture, conceptual 1.0 visual authoring and controlled execution |
| Migration plan and schema formats, supported operations/conversions, change classification and impact coverage, version paths, transaction/batch/concurrency/retry mechanics, retirement/retention/purge, backup/recovery, config/permission/binding migration details and measurable criteria | OPEN |
| Module Preview, Testing & Validation | PROPOSED — Discovery 04 question 9; confirm before discussion |
| Discovery documentation collaboration workflow | ACCEPTED — direct commits to main after decision approval; editorial corrections permitted (see discovery-workflow.md) |
| Visual builder detailed scope, detailed field/relationship mechanics, form/view technical authoring contracts, versioning/migrations, preview/testing, workflows and integrations | OPEN |
| Performance, availability, backup and compliance targets | OPEN |

Status vocabulary: ACCEPTED (binding conceptual decision), PROPOSED (not approved), OPEN (requires decision), DEFERRED (explicitly postponed). No implementation should silently resolve an open security decision.

## Follow-up workstreams

See the [Discovery 03 final review](discovery/module-engine-final-review.md) for the accepted closure process and mapping of remaining issues to Runtime & Security, Module Technical Specification, Data Architecture, API & Communication, Configuration & Security/Data, Frontend & Design System, Infrastructure & Reliability, and Technical Specification & Release Engineering workstreams. The listed gates require decisions before implementation of affected mechanisms, not before further conceptual discovery. Critical cross-cutting topics include trust/isolation, controlled resource sharing, migration/recovery, revocation and privileged access. Every unresolved issue in this register remains OPEN; conceptual closure does not defer accepted 1.0 features or authorize implementation.
