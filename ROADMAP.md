# Roadmap

No delivery dates or implementation progress are asserted.

1. Product vision and organization model — conceptual baseline established.
2. Identity, authorization, user lifecycle and audit — ADR-001–012 accepted; detailed security decisions remain open.
3. Module Engine — conceptual discovery complete (Controlled Discovery Closure, 2026-12-20); ADR-013 and ADR-015–025 accepted. Remaining technical and security decisions are OPEN with follow-up workstreams and dependency gates in [Final Review](docs/discovery/module-engine-final-review.md). No implementation readiness is asserted.
4. Visual Module Builder — current Discovery 04; questions 1–5 accepted as ADR-026–030. Next proposed question: Permissions & Resource Governance, subject to confirmation. Integration Hub, workflows and automation remain subsequent areas; exact scope and sequencing require confirmation.
5. Data architecture, API/SDK, frontend/design system, infrastructure and security specifications.
6. Implementation planning, testing, release engineering, open-source governance and public demo.

Version 1.0 targets a production-ready product with the eleven planned modules. Delivery sequencing and module depth remain open. Docker Compose is the primary deployment direction; Kubernetes is a later/enterprise option pending confirmation of release scope.

ADR-030 establishes a shared versioned Expression Engine, visual and textual authoring over a common expression model, governed function registry, typed bounded side-effect-free evaluation, authorized contexts and dependencies, cycle detection, safe failure behavior and isolated expression testing. Automation actions remain separately governed; exact language, function signatures, limits and persistence remain open.
