# ADR-002: Roles and Permissions

Status: ACCEPTED — conceptual decision

## Decision

Support organization and project roles, built-in roles and custom roles. Permissions describe operations on resources, not merely module visibility. A user may hold different roles in different projects.

## Consequences and unresolved details

The final built-in role catalog and role assignment cardinality remain open.

## Validation

Implementation must demonstrate the accepted behavior with automated positive and negative tests. Unresolved details require a documented decision before implementation.
