# Discovery collaboration and handoff

The maintainer prefers Polish conversation, friendly informal tone, detailed practical explanations, realistic examples, diagrams or interactive prototypes where useful, and an explicit recommendation. Repository documentation remains English.

Work through one architectural question at a time. Explain tradeoffs, typically with A/B/C alternatives when meaningful. Ask for explicit approval; do not treat a recommendation or example as accepted. Record accepted decisions as numbered ADRs. Keep examples and implementation choices clearly distinguished from requirements. Do not start coding until requested.

Consolidate documentation every 3–5 accepted decisions and at discovery milestones; update ADR index, project state, open decisions and changelog. Keep prior decisions intact unless explicitly superseded. The GitHub repository is the source of truth. At a new chat, read the current main branch (starting with PROJECT_STATE.md, AGENTS.md, the workflow, ADR index and open decisions), then resume at the stated question. Use an archive only as a fallback if the repository cannot be read; flag its version and possible staleness. If information is missing, flag the gap instead of inventing a decision.

## Next conversation handoff

Documentation baseline v0.1.11 records accepted ADR-001–025. Discovery 03 questions 1–12 are resolved conceptually; Apache-2.0 is ADR-014. Question 12 accepted Option C: Hybrid Governed Developer Experience & SDK Architecture. No implementation has started. Read the current main branch rather than relying on these version numbers if the repository has advanced.

Next action: **review the remaining Module Engine open decisions with the maintainer** before declaring Discovery 03 complete. Distinguish unresolved conceptual requirements from detailed specification/implementation choices, identify any remaining architectural questions and propose whether to address them now or in a later discovery/specification phase. Confirm the next topic or phase transition rather than assuming it. Do not close open decisions, defer unapproved requirements, assign another ADR, or declare the phase complete without the maintainer's decision.

ADR-025 establishes the conceptual 1.0 developer tooling baseline, including versioned public contracts, official SDK, basic CLI, isolated offline-capable local development and fictional fixtures, validation, testing, diagnostics, packaging and external tool/CI compatibility. SDK language, CLI, runtime, test frameworks, concrete reporting, support policies and exact release gates remain open. Examples and simulations are illustrative, not implementation specifications or executed tests.

The roadmap's subsequent areas include Visual Module Builder, Integration Hub, workflows/automation, then detailed data/API/frontend/infrastructure/security specifications. Their scope, order within phases and decisions require separate confirmation.

New-chat checklist: read PROJECT_STATE.md, AGENTS.md, this workflow, ADR index and open decisions; identify the current question and relevant ADRs, then resume with the same Polish, practical, illustrated and decision-driven style. Use English for repository documentation. Exact previous conversation wording and prototype examples are not guaranteed to be preserved; approved ADRs are authoritative.

## Repository collaboration policy

Status: APPROVED by the maintainer — 2026-12-17.

- Repository: https://github.com/socialdevv/AltCloud; use direct commits to main for approved documentation changes.
- After the maintainer explicitly accepts a Discovery decision, update the ADR, index, relevant architecture, project state, open decisions and changelog, and commit without requesting separate approval for that commit.
- Non-substantive editorial corrections (typos, stale links, inconsistent wording that does not alter accepted decisions) may be committed without additional approval.
- Read the current remote state before writing, preserve unrelated changes and accepted ADRs, prefer a coherent atomic documentation commit, and avoid destructive or forced updates. If the branch changes concurrently or a write is rejected, inspect the current state and report or resolve the conflict safely.
- Verify the resulting commit and branch contents, then report the commit link and any limitations. Never claim an update succeeded before verification.
- This policy concerns project documentation during Discovery; it does not authorize implementation, unapproved architectural decisions, repository administration, deletion or a final code-contribution governance model. Future implementation requires explicit approval; contribution governance remains open.
- Updates occur during active collaboration after approval, not automatically in the background. Do not publish credentials, confidential information, real employee data or private conversation details.
