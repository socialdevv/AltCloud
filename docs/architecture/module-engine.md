# Module Engine

Read ADR-013 and ADR-015–025 for binding decisions. Discovery 03 is conceptually complete; see the [final review](../discovery/module-engine-final-review.md) for the remaining OPEN decisions, workstreams and dependency gates. This is not a completed technical specification or implementation approval.

## Module Lifecycle Management & Governance

Separate package installation, availability and instance activation. Organization administrators govern the registry, package review, approval, installation and availability. Authorized project administrators manage instances of approved modules. Trusted official distribution may bypass manual review, not security policy.

Package lifecycle vocabulary: Imported, Pending Review, Approved, Installed, Deprecated, Blocked, Uninstalled. Instance vocabulary: Draft, Active, Maintenance, Disabled, Suspended, Archived, Deleted. Organization security suspension cannot be reversed by project administrators. Availability policies support Globally Available, Selected Projects, Approval Required, Organization Only, Restricted and Mandatory; mandatory instances cannot be independently disabled by project administrators. These are conceptual policies, not necessarily mutually exclusive enum values.

Disable, suspend and uninstall retain data by default; archive allows controlled historical access subject to retention. Purge is a separate authorized, confirmed operation with dependency and retention checks. Audit all lifecycle changes. Exact state transitions, policy composition and deletion semantics remain open.

## Hybrid Module Runtime & Capability-Based Security

Support Native (official trusted implementation), Declarative (schema-driven builder without arbitrary user code) and Developer (custom code via SDK) modules as first-class modules. Isolate untrusted backend execution and frontend code. Concrete runtime technology remains open; WASM/Wasmtime, processes and containers are candidates, not decisions.

Modules declare required and optional capabilities; administrators review grants and scope. On behalf of users, both user authorization and module capability checks must pass. Background automation uses separate limited system identities. Central gateway enforces scope, authorization and audit. External modules default to no direct primary database, server filesystem, other module secrets or arbitrary network access. Prevent privilege escalation and authorization bypass; enforce CPU, memory and execution limits. Organization administrators can block modules. Capability expansion on upgrade requires renewed approval. Exact SDK, capability vocabulary, sandbox and frontend isolation mechanisms remain open.

## Governed Multi-Version Management

Support parallel compatible module versions within one installation and independent instance version pinning. Design storage and migrations to avoid unsafe shared-schema assumptions. Use SemVer 2.0.0 for core, modules, SDK and public API contracts, including prereleases. Version numbers alone do not guarantee migration safety.

Organization controls allowed update policies; projects select within those limits: Pinned, Manual, Auto Patch, Auto Minor, Latest Stable, Managed. Support release channels and maintenance windows. Capability expansion requires explicit approval regardless of policy. Organization may mandate security updates by deadline or block vulnerable versions; pins cannot override security policy.

Dependency Engine handles required and optional dependencies, core/API compatibility, conflicts, cycles and installation/update ordering. Bind dependencies to specific instances where relevant. Dependencies never grant data access automatically. Missing optional dependencies disable associated features rather than the whole module.

Update workflow: package integrity/provenance/authenticity verification, compatibility checks, capability diff, impact analysis, recovery point, migrations, health checks, activation or recovery. Audit each stage. Support staged rollout to pilot, extended and full cohorts, with ability to halt before further deployment. Recovery includes code/configuration rollback, data rollback where safe, forward recovery and emergency disable. Disclose migration reversibility and available recovery paths before updates; do not promise universal one-click rollback or lossless restoration of post-update writes.

Exact resolver, storage isolation, migration transaction boundaries, concrete signing and trust mechanics, health gates, retention and recovery mechanics remain open. Governed multi-version management, dependency engine, staged rollout and controlled recovery are accepted 1.0 architectural requirements, not implemented features.

## Policy-Based Package & Trust System

See ADR-019 for binding package verification, organization trust policies, independent dependency verification, offline operation and audit requirements. Trust and approval do not grant runtime capabilities. Concrete package format, signing and revocation mechanics remain open.

## Hybrid Governed Storage Architecture

See ADR-020. Common Data Engine governance covers Managed Storage, Dedicated Storage and approved External Data Adapters. Each instance has an independent logical data boundary. Cross-module access uses versioned contracts, never unmediated storage access. Data lifecycle is independent of package lifecycle. Physical storage and detailed sharing mechanics remain open.

## Hybrid Governed Communication Architecture

ADR-021 establishes the Module Communication Layer: Service Gateway for queries and commands, Event Bus for publish/subscribe, and a permission-filtered Contract Registry with independently versioned contracts. Resolve compatible contracts and authorized instance bindings without automatic data access grants.

Apply publication/subscription capabilities, user or limited system identities, current permissions, resource and project boundaries, explicit denies, and lifecycle policies when calling, registering, delivering, retrying or replaying. Platform-verified sender/scope metadata and correlation/causation information do not confer authority. Minimize payloads, authorize subsequent consumer operations, and keep business events separate from mandatory central audit.

Design reliable significant business events for at-least-once delivery and idempotent processing, consistency and recovery, bounded retries, protected failure diagnostics and authorized replay. Prevent event storms and uncontrolled recursion. Exact schemas, broker, protocols, ordering, event class guarantees, retention, retry/backoff, consistency mechanics and deployment topology remain open. No universal exactly-once guarantee or event sourcing requirement is implied.

## Policy-Governed Hierarchical Configuration & Secrets Management

ADR-022 establishes shared Configuration Engine contracts: versioned module definition defaults, organization, applicable project and instance settings; field-level scope, override and validation rules; permission-filtered effective values and sources. Separate user preferences and infrastructure configuration from security policies and shared business settings. Locked settings and restrictive overrides cannot weaken mandatory policies. Generated forms and custom settings interfaces use the same server-side contracts.

Validate drafts, analyze impact across instances, publish or schedule changes in accordance with application requirements, record attributable revisions, and restore only through new compatible, authorized revisions. Enforce mandatory policies regardless of stale or conflicting stored values. Migrate each instance's configuration independently and require unresolved mandatory settings or expanded capabilities to be addressed before activation. Govern configuration templates and import/export, revalidate in the target scope and exclude secret values from ordinary exports.

A central Secrets Manager provides protected encrypted-at-rest built-in storage and architectural support for approved external provider adapters. Use credential references rather than storing values in module settings; a reference never grants access. Separate metadata, binding, use and lifecycle permissions. Prefer trusted adapter-mediated use without raw disclosure; evaluate identity, capability, binding, scope, current lifecycle and secret status, explicit denies, approved destination and operation. Support controlled rotation, revocation, dependency analysis and safe provider failure. Audit without secret values; exclude raw values from ordinary settings, packages, exports, events, revisions and diagnostics. Exact schema, policy composition, encryption/key management, recovery, privilege exceptions, provider selection, rotation and implementation mechanics remain open.

## Hybrid Governed UI Architecture

ADR-023 establishes a platform-owned Application Shell, central Module UI Registry and UI Integration Layer. Support declarative platform-rendered UI and governed Custom UI, including their combination within a module. Validate declarations without execution during verification; isolate untrusted frontend code under ADR-017. Use shared, versioned integration contracts and controlled UI operations; modules cannot take over or impersonate trusted shell UI or directly access credentials or other modules' internal data and interfaces.

Resolve navigation and direct routes to eligible, scoped, compatible module instances and views, subject to current policies and authorization. Filter discoverable metadata and protect context changes. Independent names, icons and menu positions are presentation, not security controls. Authorize resource operations separately on the server.

Support pages, navigation items, dashboard widgets, contextual actions, detail panels/tabs and settings sections through declared contracts. A host explicitly declares versioned extension points; compatible contributions require governed instance bindings, current discovery/action permissions, capabilities, scope and lifecycle eligibility. Pass minimal permitted context. UI contributions do not grant data access or bypass ADR-020/021/022. Missing optional contributions or isolated UI failures should leave the host and unaffected modules usable. Disabled or suspended instances do not expose ordinary operational views or active extensions; archived access remains governed. Use common UI standards, protect diagnostic details and follow mandatory audit. Exact frontend framework, isolation, schemas, routing, slot composition, caching, design system and global surface mechanics remain open.

## Hybrid Governed Observability

ADR-024 establishes a common Observability Engine and local Operational Center for Native, Declarative and Developer modules, with shared, governed telemetry and health contracts. Provide metrics, diagnostic logs, correlated operation traces, health checks, alerts and authorized operational diagnostics, with optional external monitoring integrations. The local baseline works without mandatory internet access or external telemetry.

Separate administrative lifecycle from technical health; distinguish healthy/degraded/unhealthy, insufficient or stale evidence, and situations where ordinary operation is not expected. Exact status vocabulary and aggregation are open. Prefer platform-verified observations, validate module-reported data, bind telemetry to verified source, scope, instance and version, and assess required/optional dependency impact using actual instance bindings. Health checks are bounded and non-disruptive; loss of monitoring does not establish health or waive security/rollout checks. Distinguish shared resource measurements from attributable usage; protect against telemetry overload with bounded rates, cardinality, storage and diagnostic execution. Indicate gaps and throttling to authorized operators.

Support governed organization/project alert rules, grouping, acknowledgment and resolution, with policy-constrained maintenance handling. Diagnostic read, operational action and export permissions are distinct. Only supported, authorized runtime actions are available; recheck current scope, capabilities, lifecycle and authorization for diagnostics, retry, reload/restart or recovery. No automatic authority, universal restart, rollback or repair guarantee. Use sanitized, reviewable support exports, no secret values or unnecessary data, and no automatic external sharing. Protect queries, discovery, dependency graphs, aggregates, traces, notifications and exports under central authorization. Mandatory auditing is independent of diagnostic sampling, retention and failures (ADR-009). Exact telemetry technology, schemas, health gates, alert and incident mechanics, retention, recovery and detailed UI remain open.

## Hybrid Governed Developer Experience & SDK Architecture

ADR-025 establishes official versioned SDK/public contracts, developer documentation and examples, basic CLI, isolated local development with repeatable fictional fixtures and simulated integrations, validation, testing, diagnostics, building and packaging for the conceptual 1.0 baseline. Adapt tooling to Native, Declarative and Developer modules while preserving common foundational contracts. Support compatible external editors, test frameworks and CI/CD; no mandatory hosted service or custom IDE. The baseline local workflow works offline once dependencies are locally available.

Use SemVer under ADR-018; document compatibility, deprecation and breaking changes. Test declared Core, SDK, module and public contract versions, instance bindings, scope/capability and authorization failures, lifecycle/migrations, integrations, UI and observability. Separate simulated tests from checks against actual governed mechanisms; mocks cannot prove security enforcement. Test environments must not require live production data or secrets, and development mode cannot bypass production policy.

Developer-side validation and test reports inform but never replace package trust, independent dependency verification, organization approval, runtime authorization or rollout governance. Do not execute code or migrations during import/package verification; execution tests are separate and isolated. The complete custom IDE, hosted development/CI, broad editor and SDK-language coverage, advanced remote production debugging and complex certification are deferred; public marketplace remains unapproved. Exact SDK language, CLI, runtime, schemas, frameworks, support policies, test artifacts and release gates remain open.

## Declarative module authoring

ADR-026 establishes Visual Module Builder as a first-class authoring module, not a second runtime. Resulting declarative definitions use the common module lifecycle, capabilities, storage, versioning, UI, configuration, audit and trust contracts. Separately govern authoring and use; draft edits and copied definitions never implicitly modify active instances or grant authority. See [Visual Module Builder](visual-module-builder.md) for the conceptual authoring model and remaining decisions.

ADR-027 establishes a governed logical multi-entity model for Declarative Modules, with visual authoring independent of physical storage and UI. Data Engine governs concrete instance-owned records and stable identities, verified context, authorized reference resolution, and versioned model evolution. Do not treat logical entities as physical tables or draft edits as direct production changes. See [Visual Module Builder](visual-module-builder.md); detailed field type and relationship semantics, storage mapping and migration details remain open.

ADR-028 extends the logical model with shared versioned semantic field contracts, cardinality and referential integrity, safe relationship deletion policies, concurrency-safe scoped uniqueness and authoritative validation across all write paths. Compatible Native, Declarative and Developer modules and forms reuse common contracts. Computed and conditional evaluation is bounded, authorized and side-effect-free; no arbitrary declarative user code. Detailed registry, schema, persistence, runtime and extension mechanics remain open.

ADR-029 establishes a shared versioned UI Component Registry and common declarative render contracts for generated and visually customized forms/views/pages, complementary to ADR-023 and ADR-028. Validate stable entity/field and action bindings, component/type compatibility and versioned UI declarations. Govern all reads, aggregates and writes under existing instance, authorization, lifecycle and capability contracts; personal preferences and conditional presentation are not authority grants. Published UI is distinct from draft preview; shared form contracts do not require Builder authoring access unless actual dependencies/policy apply. Exact UI schema, rendering, queries, component extensions and action mechanisms remain open.

ADR-030 establishes a shared versioned Expression Engine, visual and textual authoring over a common expression model, governed function registry, typed bounded side-effect-free evaluation, authorized contexts and dependencies, cycle detection, safe failure behavior and isolated expression testing. Automation actions remain separately governed; exact language, function signatures, limits and persistence remain open.

ADR-031 establishes a shared logical Resource & Permission Registry and central authorization across module types, stable resource/operation identities, entity/record/field-level controls, custom business permissions, restrictive contextual policies, separated authoring and grant authority, non-granting role templates, protected derived outputs, permission inspection and isolated preview. Exact policy, query enforcement, revocation and migration mechanics remain open. The registry is integrated with the central Authorization Engine, not an independent engine. Resource declarations and version changes never automatically grant access.
