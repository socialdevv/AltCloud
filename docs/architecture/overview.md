# Architecture overview

One installation = one organization = one independent system. Multiple project workspaces share a common identity and core services, but maintain independent membership, configuration and data access boundaries.

Core conceptual services: identity/authentication, authorization, audit, user lifecycle and synchronization. The Module Engine is mandatory core (ADR-013); all business features are first-class modules using common contracts. Detailed module runtime, storage, workflow and integration contracts remain future discovery areas.

Proposed stack (NOT ACCEPTED): React, TypeScript, Vite; Rust/Axum; PostgreSQL/SQLx; REST/OpenAPI; WebSocket; Docker. No technology selection is final.

Deployment direction: Docker Compose primary; Kubernetes enterprise/later option, release scope open; native installation not planned as an officially supported 1.0 path. Application logic should not depend on containerization.

See the ADR index for binding conceptual decisions.

Module instances support organization and project scopes with definition-controlled cardinality (ADR-015). Each instance has independent configuration, data and authorization boundaries.

Module governance, hybrid runtime, governed multi-version management and policy-based package trust are accepted in ADR-016–019. See module-engine.md for requirements and unresolved implementation details.

Hybrid governed storage is accepted in ADR-020; physical storage and detailed data contracts remain open.

Hybrid governed communication is accepted in ADR-021: controlled queries and commands, asynchronous events, versioned contracts and authorization-aware instance routing. Logical components do not mandate a broker, microservices or event sourcing.

Policy-governed hierarchical configuration and secrets management are accepted in ADR-022: common configuration schemas and governance, scope-aware effective settings and revisions, generated/custom configuration UI, protected credential references and authorized secret use. Concrete schema, cryptography, providers and deployment mechanisms remain open.

Hybrid governed UI architecture is accepted in ADR-023: platform-owned Application Shell, Module UI Registry, centrally resolved instance-aware navigation, declarative and governed custom UI, and versioned, explicitly declared extension points with authorized bindings. UI visibility is not authorization; server-side resource checks, isolation and lifecycle restrictions remain mandatory. Exact frontend architecture, routing, schemas, isolation technology and design system remain open.

Hybrid governed observability is accepted in ADR-024: common telemetry and health contracts, local Operational Center, instance-aware metrics, logs, traces and dependency diagnostics, governed alerts and operational actions, plus optional external monitoring integrations. Technical health is distinct from administrative lifecycle; missing observations are not proof of health. Protect diagnostic data and preserve independent mandatory audit. Exact telemetry, health, retention, alerting and recovery mechanics remain open.

Hybrid governed developer experience and SDK architecture is accepted in ADR-025: versioned public contracts and official SDK, basic developer tooling and documentation, isolated offline-capable local development with fictional fixtures, validation, shared contract/compatibility testing, diagnostics and packaging with external tool/CI compatibility. Actual runtime enforcement must be tested separately from simulations; test success does not replace package trust, organization approval or runtime authorization. SDK language, concrete tooling, tests and release gates remain open.

Discovery 03 — Module Engine is conceptually complete under the accepted Controlled Discovery Closure process. See the [final review](../discovery/module-engine-final-review.md) for the consolidated conceptual baseline and remaining decision gates. Detailed architecture and implementation remain open; Visual Module Builder discovery is now active.

Discovery 04 is active. ADR-026 establishes Visual Module Builder as an independent first-class authoring module for Declarative Modules executed by the existing Module Engine, with shared governed contracts, draft/published separation, authorized template/definition creation and duplication, controlled preview/testing and governed publication. See [Visual Module Builder](visual-module-builder.md). Detailed product contracts and feature coverage remain open.

ADR-027 establishes the Visual Module Builder's governed logical entity model and shared visual graph/inspector. Module-owned records remain independently instance-scoped; stable entity/record identity, platform-controlled metadata and governed external references are independent of presentation and physical persistence. Data Engine and existing authorization, audit and versioned evolution contracts remain binding. Detailed type/relationship/validation mechanisms, persistence and migration are open.

ADR-028 establishes the shared governed Field Type Registry, 23 conceptual semantic types, stable field identity, explicit logical relationships, safeguarded deletion behavior and server-authoritative layered validation across write paths, including scoped uniqueness and bounded declarative computation. No physical type mapping or language is selected; detailed contracts and field-level enforcement mechanics remain open (ADR-031).

ADR-029 establishes generated and visually customized declarative forms, views and responsive module pages using shared versioned components and existing UI runtime. The conceptual 1.0 view catalogue is Table, Kanban, Calendar, List, Card/Gallery, Detail and basic Dashboard; multiple forms/views bind to shared instance-owned records. Govern conditional presentation, actions, named views and personal preferences; reuse compatible form contracts with Custom Forms. No new runtime or authorization engine, UI technology or arbitrary code is introduced.

ADR-030 establishes a shared versioned Expression Engine, visual and textual authoring over a common expression model, governed function registry, typed bounded side-effect-free evaluation, authorized contexts and dependencies, cycle detection, safe failure behavior and isolated expression testing. Automation actions remain separately governed; exact language, function signatures, limits and persistence remain open.

ADR-031 establishes a shared logical Resource & Permission Registry and central authorization across module types, stable resource/operation identities, entity/record/field-level controls, custom business permissions, restrictive contextual policies, separated authoring and grant authority, non-granting role templates, protected derived outputs, permission inspection and isolated preview. Exact policy, query enforcement, revocation and migration mechanics remain open. The registry is integrated with the central Authorization Engine, not an independent engine. Resource declarations and version changes never automatically grant access.

ADR-032 establishes visual binding, contract, mapping and extension authoring over existing platform contracts, required/optional provider-instance resolution, governed references, typed mappings and bounded transformations, eligible declarative query/command/event and UI extension contracts, approved integration consumption, basic dependency graph, compatibility review and isolated binding tests. Exact schemas, target resolution, reference/synchronization, failure, adapter and product coverage details remain open. Reuse existing registries, Configuration and Dependency Engines, Service Gateway, Event Bus, UI Integration Layer and approved adapters; no duplicate runtime or implicit authority.

ADR-033 establishes visual version history/comparison, governed schema and dependency impact analysis, SemVer recommendations, automatic proposals for unambiguous changes and visual typed migration plans, controlled retirement, isolated dry run and authorized instance preflight, independent rollout paths, reversibility/recovery assessment and migration monitoring/history. Exact storage, execution, retention, recovery and technical contracts remain open. Reuse existing Module Engine and Data Engine governance; declaration/plan preparation never authorizes production execution or weakens current security policies.
