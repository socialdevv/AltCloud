# ADR-004: Project Security Levels

Status: ACCEPTED — conceptual decision

## Decision

Organization administrators establish available security levels and assign project baselines. Project administrators may tighten but not weaken those baselines. Enforce restrictions in backend and API.

## Consequences and unresolved details

Standard, Restricted and Highly Restricted are proposed labels; exact controls and break-glass approval rules remain open.

## Validation

Implementation must demonstrate the accepted behavior with automated positive and negative tests. Unresolved details require a documented decision before implementation.
