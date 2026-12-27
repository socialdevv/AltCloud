# Project state

Documentation version: 0.1.20. Product discovery only; implementation has not started.

Discovery 03 — Module Engine: conceptually complete (Controlled Discovery Closure, Option C, accepted 2026-12-20). Questions 1–12 are accepted as ADR-013 and ADR-015–025; Apache-2.0 is ADR-014. See [final review](docs/discovery/module-engine-final-review.md) and [open decisions](docs/open-decisions.md) for the remaining workstreams and implementation dependency gates. Technical and security specifications remain open; no accepted 1.0 requirement is deferred to a later release.

Current phase: Discovery 04 — Visual Module Builder. Questions 1–8 accepted Option C as ADR-026 (Modular Governed No-Code Architecture), ADR-027 (Governed Logical Entity Model & Visual Data Designer), ADR-028 (Governed Extensible Field & Validation Architecture), ADR-029 (Hybrid Governed Visual UI Architecture), ADR-030 (Hybrid Governed Expression & Rule Architecture), ADR-031 (Hybrid Governed Resource & Permission Architecture), ADR-032 (Hybrid Governed Binding & Extension Architecture) and ADR-033 (Hybrid Governed Schema Evolution & Migration Architecture). See [Visual Module Builder](docs/architecture/visual-module-builder.md).

Next proposed topic: Discovery 04, question 9 — Module Preview, Testing & Validation (potential ADR-034). Confirm the topic with the maintainer before discussion. No new ADR is accepted or assigned in advance.

Read README.md, AGENTS.md, docs/adr/README.md and docs/open-decisions.md before continuing. ADR-001 through ADR-033 are accepted conceptual decisions. Final stack, privileged access exceptions, detailed module execution, SDK/tooling and Builder mechanics and contribution governance remain open. Apache-2.0 license text is included.

Documentation workflow: update ADRs at acceptance, consolidate every 3–5 decisions and at discovery milestones; maintain this file and changelog. Apply the maintainer-approved repository workflow in docs/discovery-workflow.md. No automatic background updates are implied.

Repository (user-confirmed): https://github.com/socialdevv/AltCloud. The main branch is the authoritative documentation source. Remote baseline v0.1.19 was read before preparing v0.1.20; verify the current head on every new session.

Read docs/discovery-workflow.md for conversation continuity.

ADR-030 establishes a shared versioned Expression Engine, visual and textual authoring over a common expression model, governed function registry, typed bounded side-effect-free evaluation, authorized contexts and dependencies, cycle detection, safe failure behavior and isolated expression testing. Automation actions remain separately governed; exact language, function signatures, limits and persistence remain open.

ADR-031 establishes a shared logical Resource & Permission Registry and central authorization across module types, stable resource/operation identities, entity/record/field-level controls, custom business permissions, restrictive contextual policies, separated authoring and grant authority, non-granting role templates, protected derived outputs, permission inspection and isolated preview. Exact policy, query enforcement, revocation and migration mechanics remain open.

ADR-032 establishes visual binding, contract, mapping and extension authoring over existing platform contracts, required/optional provider-instance resolution, governed references, typed mappings and bounded transformations, eligible declarative query/command/event and UI extension contracts, approved integration consumption, basic dependency graph, compatibility review and isolated binding tests. Exact schemas, target resolution, reference/synchronization, failure, adapter and product coverage details remain open.

ADR-033 establishes visual version history/comparison, governed schema and dependency impact analysis, SemVer recommendations, automatic proposals for unambiguous changes and visual typed migration plans, controlled retirement, isolated dry run and authorized instance preflight, independent rollout paths, reversibility/recovery assessment and migration monitoring/history. Exact storage, execution, retention, recovery and technical contracts remain open.
