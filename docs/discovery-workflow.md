# Discovery collaboration and handoff

The maintainer prefers Polish conversation, friendly informal tone, detailed practical explanations, realistic examples, diagrams or interactive prototypes where useful, and an explicit recommendation. Repository documentation remains English.

Work through one architectural question at a time. Explain tradeoffs, typically with A/B/C alternatives when meaningful. Ask for explicit approval; do not treat a recommendation or example as accepted. Record accepted decisions as numbered ADRs. Keep examples and implementation choices clearly distinguished from requirements. Do not start coding until requested.

Consolidate documentation every 3–5 accepted decisions and at discovery milestones; update ADR index, project state, open decisions and changelog. Keep prior decisions intact unless explicitly superseded. The GitHub repository is the source of truth. At a new chat, read the current main branch (starting with PROJECT_STATE.md, AGENTS.md, the workflow, ADR index and open decisions), then resume at the stated question. Use an archive only as a fallback if the repository cannot be read; flag its version and possible staleness. If information is missing, flag the gap instead of inventing a decision.

## Next conversation handoff

Documentation baseline v0.1.13 records accepted ADR-001–026. Discovery 03 — Module Engine is conceptually complete under Controlled Discovery Closure (2026-12-20); see [Module Engine Final Review](discovery/module-engine-final-review.md) for the OPEN workstreams and dependency gates. Discovery 04 — Visual Module Builder is active; question 1 accepted Option C (ADR-026: Modular Governed No-Code Architecture). No implementation has started. Read current main if the repository has advanced.

Next action: **confirm proposed Discovery 04, question 2 — Visual Data Model & Entity Designer** (potential ADR-027). Discuss conceptual modeling and visual design of module-owned business entities, entity identity and scope, data model declarations and the Data Engine boundary, including the distinction between local entities and governed references/contracts. Detailed field types, relationship semantics, physical schema, database implementation and migration mechanisms remain open; avoid deciding subsequent questions prematurely. Later candidate topics include fields/relationships, form/view authoring, rules, permissions, bindings, versioning/migrations, preview/testing, publication and 1.0 scope. Topic sequencing and specifications require confirmation.

ADR-026 establishes first-class declarative module authoring, separation of draft definitions and deployed instances, creation from scratch/eligible templates/authorized duplication, shared contracts, isolated testing and governed publication. See [Visual Module Builder](architecture/visual-module-builder.md). Examples are illustrative; Builder/Custom Forms/Automation/Integration Hub precise feature coverage and implementation remain open.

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
