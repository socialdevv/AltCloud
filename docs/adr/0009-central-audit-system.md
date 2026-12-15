# ADR-009: Central Audit System

Status: ACCEPTED — conceptual decision

## Decision

Use mandatory core plus configurable extended auditing. All modules use a shared event contract. Always record authentication attempts, permission changes, mutations, administrative operations, downloads/exports, access denials, emergency access and sensitive document reads. Ordinary reads, search and navigation are configurable. Projects may tighten auditing. Application-level audit storage is append-only; audit access itself is audited.

## Consequences and unresolved details

Retention, integrity verification, external SIEM delivery, failure behavior and event schema remain open. Never record secrets or unnecessary personal data.

## Validation

Implementation must demonstrate the accepted behavior with automated positive and negative tests. Unresolved details require a documented decision before implementation.
