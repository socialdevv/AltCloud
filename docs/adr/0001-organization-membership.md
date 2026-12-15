# ADR-001: Organization Membership

Status: ACCEPTED — conceptual decision

## Decision

Every account belongs to one organization. Project membership is independent, optional and many-to-many. Organization-only users are supported.

## Consequences and unresolved details

Membership must be checked server-side; removing a project membership must not delete the organization identity.

## Validation

Implementation must demonstrate the accepted behavior with automated positive and negative tests. Unresolved details require a documented decision before implementation.
