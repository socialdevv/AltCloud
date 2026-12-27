# ADR-033: Module Versioning, Schema Evolution & Migrations

Status: ACCEPTED
Date: 2026-12-27

## Context

Declarative Modules must evolve without silently altering live definitions, compromising data or invalidating independently versioned instances. ADR-015/016/018/020 and ADR-026–032 remain binding, including version pinning, staged rollout and recovery, independent data boundaries, stable identities, authoring/runtime separation, logical models, validation, UI, expressions, permissions and public contracts. Reuse the existing Module Engine, Data Engine, Dependency Engine, Configuration Engine, Authorization Engine, Expression Engine, Audit System and Observability Engine rather than introducing a separate Builder execution or migration runtime.

## Decision

Adopt Option C, Hybrid Governed Schema Evolution & Migration Architecture, as the conceptual 1.0 baseline. Provide visual Version Manager, Schema Diff, Impact Analyzer, Migration Designer and Migration Monitor capabilities. Automatically detect and classify changes and propose unambiguous supported transformations; require explicit decisions for ambiguous, incompatible, destructive or security-sensitive changes. Generating a plan does not authorize publication or production execution.

### Version model

Distinguish draft revisions, immutable published module versions, logical schema versions, independently versioned public contracts and the actual version deployed to each instance. Not every module version changes its data schema. Exact schema-version representation remains open. Allow authorized version history, changelog, comparison, inspection of definitions and related migration plans, permitted instance usage visibility and creation of a new draft based on an earlier version. Never directly overwrite an already published version.

Use SemVer under ADR-018; suggest a suitable version bump from change analysis. SemVer classification, data migration requirement, security approval and recovery risk are distinct concerns. Version numbers alone do not prove compatibility or migration safety.

### Schema diff and impact analysis

Compare stable technical identities of entities, records as applicable, fields, operations and other governed declarations, not mutable labels alone. Renaming a label does not recreate a resource or change its identity. Removing and recreating an identically named field does not imply the original identity or automatic restoration of its data/grants.

Classify changes by compatibility, data transformation and validation needs, security impact and risk. Consider applicable entity/field/relationship constraints, UI components and bindings, expressions and validation rules, resource and permission semantics, configuration, public contracts, module dependencies, integration/extension bindings and known stored-data dependencies. Examples include adding required fields, changing types, strengthening uniqueness, changing cardinality, removing enum values, changing operation semantics and retiring entities. Classification and exact catalogue remain open; do not infer safety from a change category alone.

Provide a permission-filtered impact analysis across known dependencies and affected instances. Identify unresolved or unverifiable dependencies without exposing protected information; no claim of complete visibility into unknown external consumers. Reject publication of invalid definitions with unresolved mandatory references/bindings. Use existing dependency, compatibility and capability approval mechanisms; do not silently broaden authority or introduce a privileged exception.

### Governed migration plans

Provide visually authorable, versioned migration plans bound to applicable source and target definitions/versions. The Builder prepares plans; execution is governed through existing Module Engine and Data Engine mechanisms. Support automatic plan proposals for unambiguous supported changes and explicit authoring of typed mappings for others. Conceptual operations include adding and renaming declarations, backfill, conversion, value mapping, split/merge, resolving verified references, changing constraints and retiring declarations; names and exact supported variants are not a technical catalogue.

Reuse bounded, context-appropriate Expression Engine transformations under ADR-030. Expressions evaluate values; only the separately authorized migration mechanism makes writes. No arbitrary user code, SQL, direct cross-module storage or network access. Validate required mappings, identity and reference resolution, value semantics and applicable integrity/authorization. Never guess business meaning, silently coerce incompatible values, discard unmapped records or automatically elevate permissions. Require explicit resolution before an unsafe/ambiguous plan can proceed.

### Retirement and retention

Definition removal is not automatic physical deletion. Provide a controlled field/entity retirement model, with active, deprecated, retired and purged as illustrative conceptual states, not a finalized state machine or requirement that every change follow every state. Flag deprecated resources and assess existing dependencies. Protect retired data according to current authorization, applicable retention, recovery needs and other independently deployed versions. Physical purge remains separately authorized and confirmed under ADR-016/020/028 with dependency, retention and audit safeguards; no indefinite retention is mandated. Restoration does not restore expired or revoked authority.

### Validation, rollout and execution

Separate structural validation; isolated dry run on fictional non-production fixtures; and independently authorized, non-mutating instance preflight of actual target state performed by governed platform mechanisms. Preflight does not grant the author production access; protect detailed and aggregated results under ADR-031. Check constraints, missing references, duplicate values, dependency/contract eligibility, authority, required configuration and recovery readiness as applicable. Test success does not replace package trust, approval, activation or runtime authorization. Revalidate relevant state and policy before and during execution where necessary; stale observations do not prove readiness.

Use independently pinned instance versions and applicable organization/project update policies under ADR-018, including staged rollout and ability to halt. A published version is not automatically deployed everywhere. Resolve a supported, validated migration path from the actual source version; intermediate transitions may be required. Do not silently skip required transforms. Prepare appropriate verified recovery point and plan, execute under verified, scoped authorized actor or limited system identity with required capabilities and policies, validate resulting state and health, then activate or stop/recover. No bypass of current mandatory security restrictions; respect maintenance requirements. Account for concurrent writes, interruption, retries and prevention of unintended duplicate transformations; exact transactions, locks, batching, consistency and resumability mechanics remain open. No guarantee of universal zero downtime.

### Recovery, observability and audit

Assess reversibility, available recovery paths, risks (including writes after update) and limitations before execution. Distinguish compatible definition rollback, data recovery/rollback when safe, forward recovery and emergency disable under ADR-018. Do not promise universal one-click rollback or lossless restoration. If required safety/recovery conditions are unmet, stop or secure affected operations under existing lifecycle policies and require governed resolution. Rollback never restores revoked permissions, invalidated secrets, blocked capabilities or security-suspended versions contrary to current policy.

Provide permission-filtered Migration Monitor and attributable migration history (source/target, status, actor, approvals, progress, errors and recovery paths as applicable) via shared observability and lifecycle contracts; protect diagnostics, data and metadata, never log secrets. Record mandatory central audit at relevant stages; migration history and telemetry are not substitutes for audit. Separate preparation, review/approval and instance execution authority.

## Conceptual 1.0 scope

Version history and comparison, stable identities, change detection/classification and SemVer recommendations, basic impact analysis, automatic proposals for safe unambiguous changes, visual migration design and typed mappings, governed retirement, isolated dry run and authorized instance preflight, independent instance update paths, recovery assessment/controls, basic migration monitor/history and existing security/audit. Advanced AI recommendations, complex divergent-branch merging, advanced plan optimization and universal external-system migrations are outside this minimum; future scope remains open, no accepted requirement deferred. This is not a new independent runtime or a storage technology selection.

## Rationale

Option A (automatic schema evolution) has low authoring friction but cannot reliably infer business meaning or resolve destructive/security-sensitive changes. Option B (manual migration architecture) provides control but requires repetitive technical work and reduces no-code usability. Option C combines assisted detection and unambiguous proposals with explicit authorized decisions, validation, controlled execution and recovery at the cost of greater specification and conformance testing complexity.

## Open details

Physical storage and schema representation, migration plan format, exact operation/conversion catalogue, identity and change classification algorithms, impact-analysis coverage, transactional/batch/resume/locking and concurrency semantics, version-path resolution, retention and purge implementation, recovery-point/backup formats and recovery mechanics, detailed configuration/permission/binding migration contracts, performance limits, monitor/UI details and measurable acceptance criteria remain OPEN. No prior ADR is superseded; no implementation is authorized. All examples, identifiers, risk labels, counts and prototypes are illustrative.

## Proposed verification

Test stable identity and data across rename, add/required-field backfill, ambiguous conversion failure without guessing, incompatible enum/reference and uniqueness/cardinality changes, missing UI/rule/permission/contract dependencies, removal without implicit purge, independently pinned instance migration and supported multi-step paths, rejected unauthorized changes and protected preflight/diagnostics, stale preflight revalidation, interruption/retry without duplicate effects, concurrent writes, recovery with and without safe reversibility or post-update writes, revoked authority not restored by rollback, and central audit throughout. Include positive authorized paths and negative cases. These are proposed tests, not executed results.
