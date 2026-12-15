# ADR-007: Granular Resource-Level Authorization

Status: ACCEPTED — conceptual decision

## Decision

Support module, collection (including nested categories) and individual resource scopes. All modules, including visual modules, use one central authorization engine. Support direct grants and denies at supported scopes.

## Consequences and unresolved details

Resource hierarchy, inheritance, moves and list/search filtering must be specified and tested before implementation.

## Validation

Implementation must demonstrate the accepted behavior with automated positive and negative tests. Unresolved details require a documented decision before implementation.
