# Discovery 03 — Module Engine Final Review

Status: ACCEPTED — Controlled Discovery Closure (Option C)
Decision date: 2026-12-20
Baseline before closure: v0.1.11, commit 8f15d48a092ef10247f3a134142519fe8112f5a5

## Outcome

The maintainer accepted controlled conceptual closure of Discovery 03. All twelve Module Engine discovery questions have accepted conceptual decisions (ADR-013 and ADR-015–025); ADR-014 separately establishes Apache-2.0 licensing. The reviewed foundational architecture is suitable for subsequent product discovery. This is a process milestone, not a new numbered architecture decision, completed technical specification, implementation approval, security audit, or production-readiness claim.

All existing accepted ADRs remain binding. No previously open technical or architectural issue is resolved by this closure; no accepted 1.0 requirement is postponed to a later release. The remaining issues are assigned to follow-up workstreams with dependency gates. The workstream labels and exact scheduling are planning aids, not a new final phase sequence, technical selection, or delivery commitment.

## Consolidated conceptual baseline

| Question | ADR | Accepted foundation |
|---|---|---|
| 1 | [013](../adr/0013-minimal-core-and-first-class-modules.md) | Minimal mandatory Core; independently activatable first-class business modules |
| 2 | [015](../adr/0015-scope-aware-multi-instance-architecture.md) | Organization/project scope, definition-governed cardinality, isolated instance identity/configuration/data/permissions |
| 3 | [016](../adr/0016-module-lifecycle-and-governance.md) | Separate package installation, availability, approval and instance lifecycle; retain data by default |
| 4 | [017](../adr/0017-hybrid-module-runtime.md) | Native, Declarative and Developer modules; governed runtime, capabilities and untrusted code isolation |
| 5 | [018](../adr/0018-governed-multi-version-management.md) | Compatible parallel versions, independent version pins, dependency engine, staged updates and controlled recovery |
| 6 | [019](../adr/0019-policy-based-package-and-trust.md) | Organization-governed trust and package verification without executing package code or migrations |
| 7 | [020](../adr/0020-hybrid-governed-storage.md) | Instance-bound Data Engine, managed/dedicated storage and governed external adapters |
| 8 | [021](../adr/0021-hybrid-governed-communication.md) | Service Gateway, Event Bus and versioned permission-filtered contracts; authorized instance bindings |
| 9 | [022](../adr/0022-policy-governed-configuration-and-secrets.md) | Policy-governed hierarchical settings, configuration revisions and central Secrets Manager |
| 10 | [023](../adr/0023-hybrid-governed-ui-architecture.md) | Application Shell, declarative/custom UI and governed versioned UI extension points |
| 11 | [024](../adr/0024-hybrid-governed-observability.md) | Local Operational Center, protected telemetry and authorized operational actions; optional external monitoring |
| 12 | [025](../adr/0025-hybrid-governed-developer-experience.md) | Versioned public SDK/contracts, isolated fictional-data local development, testing, validation and package tooling |

See [Module Engine](../architecture/module-engine.md), [architecture overview](../architecture/overview.md), and the [ADR index](../adr/README.md) for normative requirements and detail.

### Cross-cutting boundaries

- One installation serves one organization; organization/project membership, module instance boundaries and resource permissions remain independent.
- Central authorization is server-side, deny by default, with explicit denies and mandatory policies. User or limited system identity authorization, module capabilities, instance eligibility and scope/bindings are distinct checks.
- Package integrity, publisher trust, review, validation, compatibility, installation and runtime authorization are distinct. Neither UI visibility nor successful tests nor a dependency grants access.
- Mandatory central audit remains independent of diagnostic telemetry and business events. Never expose raw secrets in ordinary settings, logs, packages, exports or UI.
- Native, Declarative and Developer modules share foundational contracts; their trust and implementation/isolation mechanisms need not be identical.
- The accepted local and offline-capable baseline does not rely on mandatory central AltCloud services. No particular stack, process boundary, database, broker, manifest syntax or SDK language is selected.

## Remaining decisions and dependency gates

All issues referenced below remain OPEN unless separately accepted in an ADR. The [open decisions register](../open-decisions.md) is authoritative. Gates mean that applicable decisions must be settled before implementing the affected mechanisms, not that every topic must be resolved before further conceptual discovery.

| Workstream | Topics to resolve | Dependency gate |
|---|---|---|
| Runtime & Security Architecture | Runtime technology; backend/frontend isolation and threat model; capability vocabulary and grants/revocation; resource/execution limits | Before implementing untrusted module execution and capability enforcement |
| Module Technical Specification | Manifest and cardinality rules; lifecycle transitions and policy composition; package format, signing, keys, SBOM, trust revocation and active-package response; dependency resolution, rollout gates, migration and recovery semantics | Before implementing registry/import, lifecycle, dependency resolution, package trust or updates |
| Data Architecture | Physical isolation, schema/file storage, controlled sharing, cross-module transactions, backup/restore formats and guarantees | Before implementing the affected storage, sharing and recovery behavior |
| API & Communication Architecture | Protocol/broker, contracts/envelope schemas, ordering/delivery by event class, retention, replay/retries, version adapters and consistency | Before implementing governed service/event communication |
| Configuration & Security/Data Architecture | Configuration schema, merge and conflict semantics, apply modes, revisions/retention, concurrency, migration and approval; secret encryption, key management, protected backup/recovery, privileged access, rotation and provider coverage | Before implementing configuration enforcement or secret storage/use; resolve policy semantics first |
| Frontend & Design System | Stack, untrusted UI isolation, bridge/SDK, manifest/declarative schemas, route/extension format and composition, refresh/cache, accessibility/localization, design system and shell surfaces | Before implementing the affected UI integrations and trusted shell |
| Infrastructure & Reliability | Telemetry contracts/backends, instrumentation and attribution, health states/gates, retention, sampling, quotas, alerts/incidents, external integrations, support bundle sanitation, recovery and operational UI | Before implementing observability and operational automation |
| Technical Specification & Release Engineering | SDK language(s), API/package layout, CLI, local runtime, test frameworks/fixtures, compatibility/support/deprecation, CI integration, report schemas, release gates/evidence | Before implementing and claiming supported SDK/tooling and release controls |

### Critical unresolved cross-cutting issues

1. **Trust and isolation:** establish runtime threat boundaries, capabilities and limits before executing untrusted code.
2. **Resource sharing:** settle explicit authorization and controlled resource sharing semantics before implementing cross-instance/project sharing. Do not equate collaboration, package distribution or dependency bindings with access to business data.
3. **Migration and recovery:** specify failure behavior, reversibility, recovery guarantees and operator authority before implementation. Do not promise universal or lossless rollback.
4. **Revocation:** define the current-policy response for active packages, capabilities, credentials, queued work and UI when trust or authorization changes; no stale grants may be treated as authority.
5. **Privileged access:** resolve Owner access in restricted projects and break-glass before final authorization specifications. No new Super Admin exception is approved.
6. **Other platform dependencies:** identity/SCIM precedence, authentication defaults/recovery, role hierarchy, delegation and resource inheritance/moves, audit integrity/retention/delivery/failure, stack/repository layout, Kubernetes scope, contribution governance, performance/availability/backup/compliance targets and module acceptance criteria remain open under their respective product, security, architecture or release workstreams.

## Next discovery handoff

Proposed next phase: **Discovery 04 — Visual Module Builder**. Confirm its start/topic with the maintainer; no new numbered ADR is accepted or predetermined.

Suggested first question: **Visual Module Builder — Product Role, Module Creation Model & Boundaries**. Discuss the intended authoring model, relationship between Declarative modules, Custom Forms and the future Automation Engine, and the division between no-code business configuration and developer-only functionality. Subsequent questions may address data models/field types and relationships, views/forms, validation, permissions, lifecycle/migrations, test/preview and publication. These are candidate topics, not accepted feature specifications or an approved question sequence.

Visual Module Builder remains a planned 1.0 module. Integration Hub and workflows/automation remain subsequent discovery areas. Preserve accepted Module Engine contracts; obtain explicit decisions if later requirements expose a genuine unresolved conceptual gap. Do not start implementation without explicit maintainer approval.

## Review limitations

This review assesses conceptual documentation, not executable software. No implementation or software tests exist in this baseline; no security certification, production readiness, numeric performance target, delivery date or completed technical specification is claimed. The illustrative leave-management flow and builder prototype used in discussion are examples, not specifications.
