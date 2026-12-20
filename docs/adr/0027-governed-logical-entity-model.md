# ADR-027: Visual Data Model & Entity Designer

Status: ACCEPTED
Date: 2026-12-20

## Context

Declarative Modules require reusable, multi-entity business data models independent of their forms, views and physical persistence. ADR-007/009/013/015–026 remain binding, particularly scope-aware instances, Data Engine governance, runtime capabilities, communication, versioning and authoring/published separation.

## Decision

Adopt Governed Logical Entity Model & Visual Data Designer (Option C), accepted in Discovery 04, question 2.

### Logical models and identity

Support visual authoring of logical Entity Definitions in a Declarative Module definition, including multiple business entities subject to applicable policy and platform limits. An Entity Definition describes a kind of business data; an Entity Record is a concrete object in a particular governed module instance. Do not equate entities with physical database tables or generate the authoritative data model from a particular form. Data Engine mediates persistence, validation, isolation and lifecycle under ADR-020; the database engine and physical mapping remain open.

Provide stable definition and record identities, distinct from mutable authoring names, display labels and business identifiers. Bind compatible references, permissions, views and other contributions to stable identities and applicable instance context rather than mutable display labels. Changing a presentation label alone must not change resource identity or access rights. Exact identifier formats, uniqueness rules, namespace/identity semantics across copies, versions and instances, and business identifier constraints remain open.

The platform derives and protects metadata required to enforce entity/record identity, organization/project scope, instance boundaries and isolation. Business field declarations and user inputs cannot override those security-critical attributes. Creation/update metadata may assist lifecycle and history but is not a replacement for the mandatory audit system. Exact system-managed metadata, schema, retention and visibility remain open.

### Ownership, scope and references

A module instance owns its independent logical data boundary under ADR-015/020, even when multiple instances share the same entity definitions or different compatible versions of those definitions. Resolve records within their verified instance and organization/project context. No implicit global entity access, unmediated cross-instance or cross-project data exposure, or authority arising from an organization-scoped instance is introduced. Controlled sharing remains subject to existing contracts and separate decisions.

Distinguish module-owned entities from governed external references to resources provided by other module instances or approved integrations. Expose only authorized, compatible contract discovery; bind references through the applicable governed contracts, dependencies and capabilities. A declaration, identifier or binding does not grant data access. Recheck user or limited system identity authorization, capability, explicit denies, scope, lifecycle and compatibility at actual access. Revoked or unavailable sources must not yield unauthorized data through fallback. Detailed reference types and semantics, cardinality, deletion behavior, identity resolution, consistency, synchronization and sharing remain open.

### Visual authoring and consumers

Provide a visual entity/model graph and detailed entity inspector as complementary authoring views of one shared logical model, not independently authoritative representations. Exact UI, editing interactions and rendering are open. Let eligible forms, views, workflows and services refer to applicable entity declarations through governed public contracts independently of their presentation. No new form/view or automation feature set is approved.

Apply central server-side authorization and mandatory audit to all relevant record operations, including search, lists, exports, UI, API and background work, subject to resource-level permissions, instance eligibility, module capabilities and scope. Defining an entity, field or reference does not confer authority. No separate Builder authorization engine, privileged exception or arbitrary user code is introduced.

### Versioning and evolution

The logical model forms part of the versioned module definition. Draft design and preview remain separate from running instance data and published versions under ADR-018/020/025/026. Validate models; assess compatibility and change impact and govern release, migration, rollout and recovery according to prior ADRs. Draft changes, including entity removal, do not directly alter or delete production data; respect independently pinned instances. Exact change classification, migration/retention/removal behavior and recovery mechanics remain open.

## Rationale and consequences

Option A (form-driven data model) is accessible but couples data to a particular presentation and constrains more complex business models. Option B (relational schema designer) offers technical control but exposes storage-oriented concepts and raises the authoring barrier. Option C provides a shared logical business model, usable through visual authoring, independently of physical storage and presentation, while preserving Data Engine governance. It requires stable identity, consistent contract resolution, validation and controlled model evolution.

## Open details

Identifier formats and uniqueness, business identifiers, exact platform metadata, definition schema, entity limits, fields/types, relationship cardinality and semantics, validation, computed values, external reference lifecycle and data sharing, storage mapping, schema evolution/migration/deletion, and detailed Entity Designer UI remain open. No database or physical schema, expression language, relationship type catalog, view catalog, new authorization exception or implementation is selected. Illustrative identifiers, record examples, graph edges, fields, roles, counts and prototypes are not approved implementation specifications.

## Proposed verification cases

- Model multiple eligible module-owned entities and use the same validated logical model from graph and inspector views; ensure authorized consumers do not require duplicated data per view.
- Change a display label without breaking identity-based bindings or changing access rights; reject invalid or incompatible declarations.
- Resolve records of independently scoped and versioned instances without cross-instance leakage. Deny attempts to forge identity, instance or scope metadata and unauthorized cross-project access in lists, exports and background work.
- Resolve authorized compatible external references through governed contracts; reject unauthorized discovery/use, missing capabilities/bindings, explicit denies, revocation and insecure fallback upon deletion or unavailability.
- Verify that draft model edits or entity removal do not mutate deployed data; apply only governed versioned changes, compatibility checks and applicable migration/recovery rules.
- Preserve central authorization and audit across relevant operations; no secret exposure or developer-mode bypass.

These are proposed tests, not executed results.
