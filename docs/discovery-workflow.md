# Discovery collaboration and handoff

The maintainer prefers Polish conversation, friendly informal tone, detailed practical explanations, realistic examples, diagrams or interactive prototypes where useful, and an explicit recommendation. Repository documentation remains English.

Work through one architectural question at a time. Explain tradeoffs, typically with A/B/C alternatives when meaningful. Ask for explicit approval; do not treat a recommendation or example as accepted. Record accepted decisions as numbered ADRs. Keep examples and implementation choices clearly distinguished from requirements. Do not start coding until requested.

Consolidate documentation every 3–5 accepted decisions and at discovery milestones; update ADR index, project state, open decisions and changelog. Keep prior decisions intact unless explicitly superseded. The GitHub repository is the source of truth. At a new chat, read the current main branch (starting with PROJECT_STATE.md, AGENTS.md, the workflow, ADR index and open decisions), then resume at the stated question. Use an archive only as a fallback if the repository cannot be read; flag its version and possible staleness. If information is missing, flag the gap instead of inventing a decision.

## Next conversation handoff

Documentation baseline v0.1.17 records accepted ADR-001–030. Discovery 03 — Module Engine is conceptually complete under Controlled Discovery Closure (2026-12-20); see [Module Engine Final Review](discovery/module-engine-final-review.md) for OPEN workstreams and dependency gates. Discovery 04 — Visual Module Builder is active; questions 1–5 accepted Option C as ADR-026–030. No implementation has started. Read current main if the repository has advanced.

Next action: **confirm proposed Discovery 04, question 6 — Permissions & Resource Governance** (potential ADR-031). Discuss resource and field-level authorization, authoring versus runtime authority, record access, derived values and permission governance. Preserve prior ADRs; exact mechanisms remain open. Later candidate topics include permissions, bindings, versioning/migrations, preview/testing, publication and 1.0 scope; sequencing remains subject to confirmation.

ADR-026 establishes first-class declarative module authoring, separation of draft definitions and deployed instances, creation from scratch/eligible templates/authorized duplication, shared contracts, isolated testing and governed publication. ADR-027 establishes a logical multi-entity model, shared graph/inspector, stable entity/record identities, platform-controlled scope metadata, instance-owned data and governed external references. ADR-028 establishes the shared versioned Field Type Registry, 23 conceptual semantic types, stable field identity, logical cardinalities and safe deletion policies, authoritative layered validation, scoped uniqueness and bounded computed/conditional values. ADR-029 establishes generated and visually customized forms/views/pages through the common declarative runtime, shared UI Component Registry, seven conceptual 1.0 view types, named views and personal preferences, conditional presentation and declared eligible actions, and shared form contracts with Custom Forms. See the consolidated [Visual Module Builder](architecture/visual-module-builder.md). Detailed type/UI contracts, storage, reference semantics, expressions, field-level authorization, Builder/Custom Forms/Automation/Integration Hub precise feature coverage and implementation remain open.

The remaining Module Engine questions are OPEN and must be addressed before implementation of affected mechanisms. Subsequent areas include Integration Hub, workflows/automation, data/API/frontend/infrastructure/security specifications and implementation planning. Do not reopen accepted decisions without reason, resolve open decisions silently, defer accepted requirements, or start coding without explicit maintainer approval.

New-chat checklist: read PROJECT_STATE.md, AGENTS.md, this workflow, ADR index, open decisions and relevant final review/architecture; identify the current question and relevant ADRs, then resume with the same Polish, practical, illustrated and decision-driven style. Use English for repository documentation. Exact previous conversation wording and prototype examples are not guaranteed to be preserved; approved ADRs are authoritative.

## Repository collaboration policy

Status: APPROVED by the maintainer — 2026-12-17.

- Repository: https://github.com/socialdevv/AltCloud; use direct commits to main for approved documentation changes.
- After the maintainer explicitly accepts a Discovery decision, update the ADR, index, relevant architecture, project state, open decisions and changelog, and commit without requesting separate approval for that commit.
- Non-substantive editorial corrections (typos, stale links, inconsistent wording that does not alter accepted decisions) may be committed without additional approval.
- Read the current remote state before writing, preserve unrelated changes and accepted ADRs, prefer a coherent atomic documentation commit, and avoid destructive or forced updates. If the branch changes concurrently or a write is rejected, inspect the current state and report or resolve the conflict safely.
- Verify the resulting commit and branch contents, then report the commit link and any limitations. Never claim an update succeeded before verification.
- This policy concerns project documentation during Discovery; it does not authorize implementation, unapproved architectural decisions, repository administration, deletion or a final code-contribution governance model. Future implementation requires explicit approval; contribution governance remains open.
- Updates occur during active collaboration after approval, not automatically in the background. Do not publish credentials, confidential information, real employee data or private conversation details.

ADR-030 establishes a shared versioned Expression Engine, visual and textual authoring over a common expression model, governed function registry, typed bounded side-effect-free evaluation, authorized contexts and dependencies, cycle detection, safe failure behavior and isolated expression testing. Automation actions remain separately governed; exact language, function signatures, limits and persistence remain open.
