# Discovery collaboration and handoff

The maintainer prefers Polish conversation, friendly informal tone, detailed practical explanations, realistic examples, diagrams or interactive prototypes where useful, and an explicit recommendation. Repository documentation remains English.

Work through one architectural question at a time. Explain tradeoffs, typically with A/B/C alternatives when meaningful. Ask for explicit approval; do not treat a recommendation or example as accepted. Record accepted decisions as numbered ADRs. Keep examples and implementation choices clearly distinguished from requirements. Do not start coding until requested.

Consolidate documentation every 3–5 accepted decisions and at discovery milestones; update ADR index, project state, open decisions and changelog. Keep prior decisions intact unless explicitly superseded. The GitHub repository is the source of truth. At a new chat, read the current main branch (starting with PROJECT_STATE.md, AGENTS.md, the workflow, ADR index and open decisions), then resume at the stated question. Use an archive only as a fallback if the repository cannot be read; flag its version and possible staleness. If information is missing, flag the gap instead of inventing a decision.

## Next conversation handoff

Documentation baseline v0.1.10 records accepted ADR-001–024. Discovery 03 questions 1–11 are resolved conceptually; Apache-2.0 is ADR-014. No implementation has started. Read the current main branch rather than relying on these version numbers if the repository has advanced.

Suggested next question: **Discovery 03 question 12 — Module Developer Experience, SDK & Testing Contracts** (potential ADR-025; requires maintainer confirmation). This is a proposed topic, not an accepted decision.

Proposed scope to discuss one architectural question at a time:
- What shared SDK and developer-facing contracts should expose to Native, Declarative and Developer modules, and how should compatibility and capability restrictions be represented?
- How should developers create, validate, test, debug and package modules safely, using isolated non-production environments and representative fictional fixtures rather than access to live business data?
- How should local development, contract and compatibility testing, permission/scope negative tests, lifecycle and migration checks, UI integration and telemetry diagnostics relate to the established package review and release process?
- What minimum developer workflow belongs in 1.0, and what tooling or automation should be deferred? Exact SDK language, CLI, runtime, test frameworks, package formats and implementation details remain open.

After this question, review the remaining Module Engine open decisions with the maintainer before declaring Discovery 03 complete. The roadmap's subsequent areas include Visual Module Builder, Integration Hub, workflows/automation, then detailed data/API/frontend/infrastructure/security specifications. Their scope, order within phases and decisions require separate confirmation. Do not invent ADRs or close questions in advance.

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
