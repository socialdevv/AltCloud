# Authorization engine

Normative decisions: ADR-002–008 and ADR-031. Resolve applicable assignments by subject, action, project and resource scope. Subjects may receive direct or inherited assignments. Scope levels include module, collection and resource; ADR-031 elaborates governed entity, record, field, UI and other resource contracts without blanket inheritance. Apply mandatory security boundaries, then applicable denies, then allows; absent allow means deny. Owner exceptions are unresolved and must not be invented.

Provide effective permission explanations including all relevant sources, with restricted information redacted. Delegation is a separate capability; further delegation is disabled by default. Prevent escalation through role edits, group membership, mapping, resource moves and delegated grants.

Proposed verification cases: cross-project resource IDs; conflicting grants; removing one of multiple sources; nested collection denies; list/search filtering; delegation beyond scope; unauthorized role edits; background jobs and exports. Exact evaluation and cache invalidation design remain OPEN.

## Governed resource contracts (ADR-031)

ADR-031 establishes a shared logical Resource & Permission Registry and central authorization across module types, stable resource/operation identities, entity/record/field-level controls, custom business permissions, restrictive contextual policies, separated authoring and grant authority, non-granting role templates, protected derived outputs, permission inspection and isolated preview. Exact policy, query enforcement, revocation and migration mechanics remain open.

The Registry is a logical part of the central authorization architecture, not an independent authority. Resource declarations, capabilities, UI bindings, role templates and business conditions are not grants. Contextual restrictions only narrow applicable grants using trusted attributes and restricted policy evaluation; failures deny access. Custom Business Permissions never bypass checks on underlying effects. Independent field read/write authority and derived-output/input protection apply to API, lists/search/filter/order, exports/imports, automation and background operations. Explain decisions through protected diagnostics; authoring and fictional preview do not grant production access. Review versioned permission diffs, including changed semantics; no automatic grant expansion.

Additional proposed tests: record/field access, forged context, failed policy evaluation, unauthorized derived values, permission templates and changes, and authorized underlying effects. No tests have been executed.
