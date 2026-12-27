# Glossary

- Organization: the single organization served by an installation.
- Project workspace: a separately governed workspace within the organization.
- Core: mandatory system capabilities, not independently disableable business features.
- Module Engine: mandatory core capability governing business modules.
- Module definition: reusable description of a module.
- Module installation: availability of a module in an organization.
- Module instance: concrete activation in a workspace.
- ADR: architecture decision record.
- SCIM: System for Cross-domain Identity Management.
- Source of truth: authoritative source for a particular attribute.
- Audit log: append-only application-level record of auditable events.

- Data Engine: common governance for managed storage, dedicated storage and external data adapters (ADR-020).
- Query: an operation requesting information through a service contract.
- Command: an operation requesting a particular action through a service contract.
- Business event: a notification of an occurrence, distinct from an audit record.
- Contract Registry: permission-filtered catalog of module communication contracts.
- Event Bus: governed asynchronous publish/subscribe communication.
- Idempotent processing: repeated handling of the same operation or event avoids unintended duplicate effects.
- Correlation ID: identifier associating related operations; causation identifies the direct predecessor. Neither grants authority.

- Configuration Engine: shared module configuration governance, validation, inheritance, effective settings and revision lifecycle (ADR-022).
- Effective configuration: authorized resolved settings for an instance, subject to all current mandatory policies.
- Configuration revision: attributable version of published settings, distinct from a module version and audit record.
- Secrets Manager: central governance for protected credential storage, references, bindings, use, rotation and revocation.
- Secret reference: non-secret identifier for a protected credential; possession alone does not grant access.
- Secret binding: authorized association between a credential and an operation or integration in its allowed scope.

- Application Shell: platform-owned UI for shared navigation, context, session, trusted system surfaces and module view hosting (ADR-023).
- Module UI Registry: central registry of validated, versioned UI contribution contracts, resolved under instance, scope, lifecycle and authorization rules.
- UI Integration Layer: governed boundary that resolves and presents permitted module UI contributions and mediates custom UI interaction.
- Declarative UI: platform-rendered interface described through validated schemas without arbitrary user code.
- Custom UI: module-supplied interface subject to shared contracts and required isolation of untrusted code.
- UI contribution: declared module page, navigation item, widget, action, detail panel/tab or settings section.
- Extension point: explicitly declared, versioned host UI contract for compatible, authorized contributions.

- Observability Engine: common governance for module health, metrics, diagnostic logs, traces and alerts (ADR-024).
- Operational Center: built-in, permission-filtered view of local operational health, diagnostics, incidents and supported actions.
- Health status: observed technical condition, distinct from administrative lifecycle state; freshness and uncertainty matter.
- Telemetry: operational measurements and diagnostic signals, separate from mandatory audit records.
- Operation trace: correlated observations of synchronous or asynchronous work across permitted components; correlation does not establish authority or necessarily causation.
- Support bundle: authorized, minimized and sanitized diagnostic export for troubleshooting.

- Developer SDK: official versioned developer-facing integration contracts and tooling for applicable module types (ADR-025).
- Development environment: isolated, non-production environment for developing and testing modules.
- Fixture: repeatable, fictional test data or state used in a test scenario.
- Test harness: shared tooling for exercising module contracts and compatibility, distinguishing simulation from actual governed runtime tests.
- Compatibility report: test observations for declared Core, SDK, module or public-contract versions; not a trust or authorization grant.
- Release readiness: developer-side validation/test evidence for governed review, distinct from approval, package trust and runtime authorization.

- Visual Module Builder: first-class visual authoring module for governed Declarative Modules, distinct from their runtime (ADR-026).
- Draft definition: editable module authoring state, distinct from a published version and live module instances.
- Module template: eligible reusable definition used as a starting point for authoring; not an authority grant.
- Definition duplication: authorized creation of a separate definition without implicit copying of business data, permissions, secrets or integration authority.

- Logical entity model: versioned declarative data model independent of presentation and physical persistence (ADR-027).
- Entity Definition: declaration of a kind of business data within a module definition.
- Entity Record: concrete business object in a governed module instance.
- Entity identity / record identity: stable technical identity distinct from mutable display labels and business identifiers; exact formats and uniqueness semantics remain open.
- Module-owned entity: entity whose records belong to the owning module instance's logical data boundary.
- Governed external reference: declared reference to a resource exposed by an authorized compatible module/integration contract; not an access grant.
- Entity Designer / Inspector: complementary visual graph and detailed authoring views of a shared logical entity model.

- Field Type Registry: shared versioned catalogue of governed semantic field contracts (ADR-028).
- Semantic field type: logical meaning and supported operations of a field, distinct from its physical representation.
- Field identity: stable definition identity separate from mutable authoring names and labels.
- Association entity: logical entity representing a relationship with its own business attributes.
- Restrict / Detach / Controlled Cascade: governed dependent-record deletion behaviors, subject to integrity and authorization.
- Layered validation: type, field, cross-field, entity and relationship checks, authoritative on the server.
- Scoped uniqueness: single or composite constraint enforced in its declared scope, including concurrent writes.
- Computed field: value derived using bounded, authorized, side-effect-free declarative evaluation.

- UI Component Registry: shared versioned logical catalogue of compatible declarative UI components and their contracts (ADR-029), complementary to the Module UI Registry and Field Type Registry.
- Form Definition: versioned entity-bound presentation and interaction definition independent of storage.
- View Definition: versioned presentation of governed records or aggregates with compatible bindings and actions.
- Page Designer: visual composition of compatible views and components into module pages.
- Published View: named view distributed within an approved module definition version.
- Personal View Preference: user-specific presentation configuration separate from the published definition and authorization.
- Conditional UI: governed visibility/editability or presentation of conditional requirements, distinct from server-side validation and authorization.

- Expression Engine: shared governed evaluator of bounded side-effect-free declarative expressions (ADR-030).
- Expression Function Registry: versioned catalogue of typed function contracts and permitted contexts.
- Evaluation Context: authorized purpose-specific inputs to expression evaluation.
- Expression Playground: isolated fixture-based expression testing and diagnostics.

- Resource & Permission Registry: shared logical catalogue of stable governed resources and operations integrated with the central Authorization Engine (ADR-031); declarations are not grants.
- Custom Business Permission: declared operation for a named business action, distinct from permission to perform its underlying effects.
- Security Policy Profile: restricted contextual policy evaluation that narrows applicable grants and fails closed, distinct from business rules.
- Permission Designer: visual declaration of resources, operations and proposed restrictions/templates, not independent grant administration.
- Role template: suggested permissions for authorized administrator review and mapping, not an automatic role or grant.
- Permission Inspector: protected explanation of effective resource authorization.
- Access Preview: isolated fictional testing of access behavior without production data or impersonation.
- Permission diff: version-to-version review of resource/operation identity, meaning and scope changes.

- Binding Declaration: reusable versioned statement of a required or optional eligible contract (ADR-032).
- Binding Resolution: approved mapping of a declaration to a verified compatible provider instance or integration in an installation context; not a runtime access grant.
- Binding Designer: visual authoring of governed data, communication, integration and UI bindings.
- Contract Designer: visual declaration of eligible public module contracts.
- Mapping Editor: typed mapping of permitted data to contract parameters, with bounded governed transformations.
- Extension Designer: visual declaration of eligible host extension points and compatible contributions using shared UI contracts.
- Dependency & Binding Graph: protected view of declared dependencies, resolution and compatibility, not a substitute for authorization.
- Required / Optional Binding: required dependency must be resolved compatibly before activation; optional missing dependency disables associated features.

- Draft Revision: editable revision of a module definition, distinct from an immutable published version (ADR-033).
- Schema Version: version of the logical data contract, distinct from module and public-contract versions.
- Instance Version: actual module version used by a governed instance.
- Version Manager: visual history, comparison and version-authoring surface.
- Schema Diff: comparison of versioned declarations using stable identities and semantics.
- Impact Analyzer: permission-filtered assessment of known affected dependencies and change risks.
- Migration Designer: visual declaration of versioned typed migration plans, not an execution authority.
- Migration Plan: governed declaration of transformations and conditions between applicable definition versions.
- Isolated Dry Run: non-production migration trial with fictional fixtures.
- Instance Preflight: separately authorized non-mutating assessment of actual target instance readiness.
- Retirement: controlled removal from an active definition without implicit physical purge.
- Migration Monitor: protected progress, diagnostics and history for governed migration execution.
- Forward Recovery: controlled completion or corrective evolution rather than reversal of a failed update.
