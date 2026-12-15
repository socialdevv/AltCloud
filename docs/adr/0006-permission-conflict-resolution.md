# ADR-006: Permission Conflict Resolution

Status: ACCEPTED — conceptual decision

## Decision

Use Deny overrides Allow. Each applicable assignment is Allow, Deny or Not set. Any applicable Deny wins; otherwise at least one Allow is required. Default deny. Security policies are mandatory boundaries.

## Consequences and unresolved details

Owner exception semantics remain open. Explain decisions without leaking restricted resource information.

## Validation

Implementation must demonstrate the accepted behavior with automated positive and negative tests. Unresolved details require a documented decision before implementation.
