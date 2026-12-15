# ADR-005: Permission Inheritance and Direct Assignment

Status: ACCEPTED — conceptual decision

## Decision

Support inherited grants through roles, teams, organizational units and project groups, plus direct individual assignments. Users may belong to multiple teams. Show the sources of effective permissions. Removing one source must not remove independent grants.

## Consequences and unresolved details

Detailed hierarchy, group propagation and leader authority require specification; no inheritance may bypass project boundaries.

## Validation

Implementation must demonstrate the accepted behavior with automated positive and negative tests. Unresolved details require a documented decision before implementation.
