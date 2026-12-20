# ADR-031: Permissions & Resource Governance

Status: ACCEPTED
Date: 2026-12-20

## Decision

Adopt Option C, Hybrid Governed Resource & Permission Architecture, as the conceptual 1.0 baseline. Native, Declarative and Developer Modules and Core use the same governed resource and permission contracts. Provide a logical Resource & Permission Registry integrated with the central Authorization Engine (ADR-002–008). The registry declares resources and operations; it is not a second authority, a grant store or a mandated separate service. Preserve existing organization/project boundaries, assignments, explicit deny precedence, delegation and default deny. Capabilities and permission grants are independent requirements.

## Resource and operation model

Declare stable technical identities for governed resources and operations, independent of mutable labels. Conceptual resources include organization/project scopes, module instances, entities/collections, individual records, fields, forms, views, pages, actions, configuration and module definitions. This is a logical structure, not unconditional inheritance or a physical schema. Existing applicable grant/deny and inheritance rules continue to govern; detailed resource hierarchy and move semantics remain open.

Support common applicable operations, not just CRUD: discovery, reading, creation, updates, deletion, import/export, archive/restore, execution, configuration and permission management. These names are illustrative; exact vocabulary and applicability remain open. Modules may declare stable Custom Business Permissions for named business actions. A business permission does not replace authorization for each underlying protected read, write or effect. A declaration, relationship, reference, binding or installed capability never grants access.

Support entity-, record- and field-level authorization in 1.0, including independently governed field read and write authority. Form, view, page and action access is separately governed; access to a presentation does not imply access to its records or fields. Do not send unauthorized field values to clients or disclose restricted metadata. Conditional UI and business validation are not security controls.

## Assignments and contextual restrictions

Combine existing static assignments with controlled contextual restrictions on granted access. Illustrative record scopes include eligible instance records, own, created by, assigned, team/department and custom conditions. These examples do not select a team hierarchy, attribute ownership model or closed policy catalogue. A contextual condition may narrow an applicable grant; it cannot manufacture one, override an applicable deny, weaken mandatory policy or cross organization/project/instance boundaries. Resolve identity, record and organizational context from trusted authoritative sources. Untrusted inputs or self-assignment of security-critical attributes cannot elevate permissions.

Provide a restricted Security Policy Profile, distinct from business rules, reusing ADR-030 expression mechanisms only where suitable for security enforcement. Allow only governed, bounded, appropriately authorized inputs and functions; no arbitrary code or side effects. Invalid, missing or failed security policy evaluation denies the affected access. Exact policy syntax, allowed context/function contracts, group semantics, evaluation and resource limits remain open.

## Authoring and runtime governance

Provide a visual Permission Designer to declare eligible resources and operations, propose contextual restrictions and role templates, and preview permission behavior. Role templates are proposals only; installation, duplication or upgrade must not automatically create roles or grant authority. Authorized administrators may review, modify and map templates to existing roles through the central governed permission administration process.

Separate design and declaration, role/grant administration, release review/approval and ordinary use. Authoring grants no automatic production data access, permission-management rights or module capabilities. Draft definitions and fictional previews do not mutate live permissions. Definition changes follow governed versioning and publication (ADR-016/018/026); ordinary authorized assignment changes are independent of module publication. No new Owner or break-glass exception.

Provide basic Permission Inspector and Access Preview with scope-aware effective access and permitted reasons (including applicable grants, denies and inheritance) through central explanation contracts; redact restricted metadata and policy details. Preview uses isolated fictional data and contexts, never impersonation, real-data access or privilege elevation. Diagnostics require their own authorization.

## Enforcement and protected derivations

Enforce all access on the server through existing central authority, including direct API and module communication, lists, search, filters, sorting, aggregation, import/export, background jobs and automation/actions. Require verified actor or bounded service identity, valid resource and instance scope, lifecycle, capability, applicable assignments and mandatory policy, contextual restrictions and appropriate resource/operation checks. Business validation and integrity remain independent. This is a logical set of checks, not a prescribed evaluation order or physical query strategy. Preserve existing central audit requirements including governed denials, and exclude secrets.

Derived results require authorization for the output and all contributing protected inputs by default. Prevent indirect disclosure through computed fields, boolean rules, aggregate values, search/filter/order behavior, validation and error messages, diagnostics, metadata, exports and action results. Do not send restricted data and rely on client hiding. No declassification or aggregate exception is approved. Detailed information-flow, inference protection and aggregate mechanics remain open.

## Versioning and 1.0 boundary

Compare resource and permission contracts across versions, including additions, removals and changed meanings or scope. Stable identity alone does not establish unchanged semantics. Review permission impact, compatibility and migration through ADR-018; expansions of capabilities/authority follow applicable approval. Do not automatically broaden existing grants after installation, duplication, upgrade or policy changes.

Conceptual 1.0 includes the shared registry and central enforcement, granular resource/record/field control, common and custom operations, controlled contextual restrictions, visual declaration and role templates, basic inspection and isolated preview, and governed permission changes. Advanced full escalation analysis and AI permission recommendations are outside this minimum; their future scope remains open. Independent authorization engines, arbitrary code and automatic grants are prohibited, not deferred.

## Rationale

Option A (fixed permission catalogue) is simpler but insufficient for extensible business modules. Option B (module-defined authorization) is flexible but fragments security enforcement and increases escalation and audit risks. Option C combines a shared authority and stable contracts with governed module-specific resources, actions and restricted context. It increases policy design, compatibility, data protection and conformance testing complexity.

## Open details

Exact resource/operation identifiers, registry schema, hierarchy/inheritance/moves, policy representation and limits, trusted attribute and team hierarchy contracts, applicability of field operations, permission persistence, query enforcement/filtering and information-flow mechanics, propagation/revocation/cache invalidation, diagnostics and permission migration details remain OPEN. No special Owner or break-glass semantics are selected. No prior ADR is superseded; no implementation is authorized.

## Proposed verification

Test renamed resources/operations retaining identity, independent module-instance scopes, applicable denies and absent grants, custom action checks with unauthorized underlying operations, independent field read/write checks, hidden UI and direct API bypass attempts, record filtering and forged context, failed security expressions, unauthorized metadata and derived/output inference, list/search/export/import/background and automation paths, authoring/runtime separation, non-granting templates, isolated previews and redacted explanations, version changes without privilege expansion, revocation and mandatory audit. Test positive authorized paths as well as negative cases. These are proposed tests, not executed results.
