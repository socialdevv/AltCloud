# Roadmap

No delivery dates or implementation progress are asserted.

1. Product vision and organization model — conceptual baseline established.
2. Identity, authorization, user lifecycle and audit — ADR-001–012 accepted; detailed security decisions remain open.
3. Module Engine — conceptual discovery complete (Controlled Discovery Closure, 2026-12-20); ADR-013 and ADR-015–025 accepted. Remaining technical and security decisions are OPEN with follow-up workstreams and dependency gates in [Final Review](docs/discovery/module-engine-final-review.md). No implementation readiness is asserted.
4. Visual Module Builder — current Discovery 04; questions 1–8 accepted as ADR-026–033. Next proposed question: Module Preview, Testing & Validation, subject to confirmation. Integration Hub, workflows and automation remain subsequent areas; exact scope and sequencing require confirmation.
5. Data architecture, API/SDK, frontend/design system, infrastructure and security specifications.
6. Implementation planning, testing, release engineering, open-source governance and public demo.

Version 1.0 targets a production-ready product with the eleven planned modules. Delivery sequencing and module depth remain open. Docker Compose is the primary deployment direction; Kubernetes is a later/enterprise option pending confirmation of release scope.

ADR-030 establishes a shared versioned Expression Engine, visual and textual authoring over a common expression model, governed function registry, typed bounded side-effect-free evaluation, authorized contexts and dependencies, cycle detection, safe failure behavior and isolated expression testing. Automation actions remain separately governed; exact language, function signatures, limits and persistence remain open.

ADR-031 establishes a shared logical Resource & Permission Registry and central authorization across module types, stable resource/operation identities, entity/record/field-level controls, custom business permissions, restrictive contextual policies, separated authoring and grant authority, non-granting role templates, protected derived outputs, permission inspection and isolated preview. Exact policy, query enforcement, revocation and migration mechanics remain open.

ADR-032 establishes visual binding, contract, mapping and extension authoring over existing platform contracts, required/optional provider-instance resolution, governed references, typed mappings and bounded transformations, eligible declarative query/command/event and UI extension contracts, approved integration consumption, basic dependency graph, compatibility review and isolated binding tests. Exact schemas, target resolution, reference/synchronization, failure, adapter and product coverage details remain open.

ADR-033 establishes visual version history/comparison, governed schema and dependency impact analysis, SemVer recommendations, automatic proposals for unambiguous changes and visual typed migration plans, controlled retirement, isolated dry run and authorized instance preflight, independent rollout paths, reversibility/recovery assessment and migration monitoring/history. Exact storage, execution, retention, recovery and technical contracts remain open.
