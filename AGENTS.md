# Agent instructions

Read the product scope, architecture overview, ADR index and open decisions before proposing changes. ACCEPTED requirements are binding; PROPOSED ideas are not approved; OPEN questions require a maintainer decision; DEFERRED items are not current scope. Do not start implementation without an explicit request. Do not choose a stack, license, protocol library or module runtime on the maintainer's behalf.

Preserve single-organization, multi-project boundaries. Enforce authorization on the server for every resource operation, including lists, search, exports and background jobs. Default deny; respect explicit denies and security policies. Use central audit and identity contracts. Never log secrets. Do not invent Super Admin exceptions. Never silently weaken security or remove accepted features to simplify implementation.

For changes, identify affected ADRs, document assumptions, propose tests for positive and negative cases, and flag unresolved decisions. Do not claim tests were run or features implemented unless verified. Keep documentation in English. Use fictional organizations, projects, people and data in examples and demos. Keep public documentation and examples organization-neutral; do not identify real organizations, customers or prospective adopters without explicit maintainer approval.

For discovery conversations, follow docs/discovery-workflow.md. Continue from PROJECT_STATE.md; do not reopen accepted decisions without a concrete reason or maintainer request.

Repository collaboration: follow the maintainer-approved policy in docs/discovery-workflow.md. Read current main before edits; commit approved documentation directly to main without separate commit approval. Non-substantive editorial corrections are permitted. Verify the commit and report its link. Do not extend this permission to implementation or destructive operations.
