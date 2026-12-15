# Authorization engine

Normative decisions: ADR-002–008. Resolve applicable assignments by subject, action, project and resource scope. Subjects may receive direct or inherited assignments. Scope levels are module, collection and resource. Apply mandatory security boundaries, then applicable denies, then allows; absent allow means deny. Owner exceptions are unresolved and must not be invented.

Provide effective permission explanations including all relevant sources, with restricted information redacted. Delegation is a separate capability; further delegation is disabled by default. Prevent escalation through role edits, group membership, mapping, resource moves and delegated grants.

Proposed verification cases: cross-project resource IDs; conflicting grants; removing one of multiple sources; nested collection denies; list/search filtering; delegation beyond scope; unauthorized role edits; background jobs and exports. Exact evaluation and cache invalidation design remain OPEN.
