# Project state

Documentation version: 0.1.17. Product discovery only; implementation has not started.

Discovery 03 — Module Engine: conceptually complete (Controlled Discovery Closure, Option C, accepted 2026-12-20). Questions 1–12 are accepted as ADR-013 and ADR-015–025; Apache-2.0 is ADR-014. See [final review](docs/discovery/module-engine-final-review.md) and [open decisions](docs/open-decisions.md) for the remaining workstreams and implementation dependency gates. Technical and security specifications remain open; no accepted 1.0 requirement is deferred to a later release.

Current phase: Discovery 04 — Visual Module Builder. Questions 1–5 accepted Option C as ADR-026 (Modular Governed No-Code Architecture), ADR-027 (Governed Logical Entity Model & Visual Data Designer), ADR-028 (Governed Extensible Field & Validation Architecture) ADR-029 (Hybrid Governed Visual UI Architecture) and ADR-030 (Hybrid Governed Expression & Rule Architecture). See [Visual Module Builder](docs/architecture/visual-module-builder.md).

Next proposed topic: Discovery 04, question 6 — Permissions & Resource Governance (potential ADR-031). Confirm the topic with the maintainer before discussion. No new ADR is accepted or assigned in advance.

Read README.md, AGENTS.md, docs/adr/README.md and docs/open-decisions.md before continuing. ADR-001 through ADR-030 are accepted conceptual decisions. Final stack, privileged access exceptions, detailed module execution, SDK/tooling and Builder mechanics and contribution governance remain open. Apache-2.0 license text is included.

Documentation workflow: update ADRs at acceptance, consolidate every 3–5 decisions and at discovery milestones; maintain this file and changelog. Apply the maintainer-approved repository workflow in docs/discovery-workflow.md. No automatic background updates are implied.

Repository (user-confirmed): https://github.com/socialdevv/AltCloud. The main branch is the authoritative documentation source. Remote baseline v0.1.16 was read before preparing v0.1.17; verify the current head on every new session.

Read docs/discovery-workflow.md for conversation continuity.

ADR-030 establishes a shared versioned Expression Engine, visual and textual authoring over a common expression model, governed function registry, typed bounded side-effect-free evaluation, authorized contexts and dependencies, cycle detection, safe failure behavior and isolated expression testing. Automation actions remain separately governed; exact language, function signatures, limits and persistence remain open.
