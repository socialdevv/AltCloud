# ADR-008: Permission Delegation

Status: ACCEPTED — conceptual decision

## Decision

Explicitly authorize delegation separately from performing an operation. Limit delegation to authorized resources and permissions. Further delegation is optional and disabled by default. Prevent direct and indirect privilege escalation. Audit grants, revocations and delegation.

## Consequences and unresolved details

Whether an access administrator can grant rights they cannot exercise, and downstream revocation semantics, remain open.

## Validation

Implementation must demonstrate the accepted behavior with automated positive and negative tests. Unresolved details require a documented decision before implementation.
